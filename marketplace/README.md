# Marketplace API contract

Для поточного ДЗ **HW-29** починайте з [Observability](#observability) та [Grading](#grading).
Усі npm/Compose-команди виконуються в `marketplace/` після клонування репозиторію.
Розділ HW-12 нижче збережено як окремий SQL-стенд попереднього завдання.

Домашнє завдання виконане за **варіантом Б — runtime-валідація на кордоні**.
Nest-застосунок використовує `express-openapi-validator` для перевірки запитів і відповідей за `openapi/openapi.yaml`. Товари, замовлення та ключі ідемпотентності зберігаються в PostgreSQL. Старий `src/app.ts` залишено лише для історичних unit-тестів; production entrypoint — `src/main.ts` → `AppModule`.

Публічний POST `/orders` створює draft: початковий контракт не містить покупця чи оплати, тому використовується технічний гостьовий користувач, без списання балансу й запасів. Транзакційний оплачуваний checkout із HW-14 залишається окремим сценарієм `src/checkout.ts`. ID товару беріть із GET `/products` (після seed, наприклад, `1`).

## Redis: кеш, сесії, ліміти, черга

Гілка `hw-23`, збірка `tsc`, BullMQ 6, ioredis 5, TypeScript `~6.0.3`.
`GET /products/:productId/card` читає картку з продавцем, залишком та агрегатами
продажів paid/shipped через JOIN/LATERAL у PostgreSQL. Це дорожче за старий
простий `GET /products/:productId`, контракт якого збережений. Bigint суми й
лічильники нової картки — рядки. Cache-aside у `src/redis/cache.ts`: промах →
SQL → `SET EX`, влучання → Redis. Кожен запис отримує TTL `300 + randomInt(61)`:
300–360 с. Після успішного COMMIT checkout, створення order та зміна статусу
замовлення видаляють картки всіх зачеплених товарів. Rollback і idempotent replay
не інвалідують кеш. DEL атомарно видаляє також cache-fill lease; запис кеша через
Lua перевіряє власника lease, тому читач, що почав роботу до COMMIT, не відновить
старе значення після інвалідації. Помилка Redis не скасовує committed order:
TTL лишається резервним обмеженням застарілості. Checkout завжди перевіряє
актуальний залишок у транзакції PostgreSQL.

На холодному ключі `SET lock:… token NX PX 10000` обирає одного читача, решта
чекає 20–40 мс й перечитує кеш. Після захоплення є повторний GET, щоб запізнілий
клієнт не робив зайвий SQL. Звільнення — тільки Lua compare-and-delete свого
токена. Очікування обмежене 12 с; помилка Redis, OOM на записі чи зникнення лока
дають fallback до БД. Помилки самої БД поширюються без прихованого повтору.

**Якщо stampede-лок зламається**, кілька клієнтів одночасно прочитають БД і
запишуть кеш: зростуть навантаження та можлива застарілість картки. Це прийнятно
для похідних даних, оскільки кеш не підтверджує оплату й не списує stock.
Пауза процесу довша за TTL або eviction може дозволити двох власників; compare-
and-delete захищає лише звільнення чужого лока. Бізнес-інваріанти залишаються
в SQL-транзакціях та UNIQUE/inbox. Для захисту записів локом знадобився б fencing
із перевіркою монотонного токена самим сховищем, а не GET перед записом.

Compose містить **два процеси Redis**: `redis-cache` на 6379 із `maxmemory 64mb`,
`allkeys-lru`, без persistence; `redis-queue` на 6380 із `maxmemory 256mb`,
`noeviction`, AOF `everysec` та власним volume. Політика пам'яті спільна для всіх
logical DB одного процесу, тому SELECT не розділив би ці вимоги. BullMQ не може
надійно працювати при довільному eviction його ключів —
[документація BullMQ](https://docs.bullmq.io/guide/going-to-production).
При заповненні queue-інстансу записи отримають OOM: потрібні моніторинг пам'яті,
retention і capacity planning. AOF everysec допускає втрату приблизно останньої
секунди при аварії самого Redis; це не гарантія exactly-once доставки.

**Сесії та лімітер розміщені в `redis-queue`**, щоб LRU не розлогінював людей і
не скидав ліміти. `GET /session` створює анонімний стан, cookie `sid` — випадкові
256 біт, HttpOnly, SameSite=Lax, Secure у production. Сесія читається на кожному
прикладному HTTP-запиті через `GETEX EX 1800`; cookie також оновлює Max-Age.
Нові сесії виділяються лише явним GET /session під спільним rate-limit.
Інші маршрути без cookie пропускають session store; невалідний або протухлий sid
не створює заміну. Запити з чинним sid подовжують наявну сесію. Healthchecks
виключені. Це ще не авторизація, особа з cookie не визначається.
Без REDIS-змінних попередні DB-only сценарії працюють, `/session` повертає 503;
при налаштованому, але недоступному state Redis старт або запит завершується
помилкою, без переходу до пам'яті процесу.

Ліміт для `/products`, `/session` та `/orders` (включно з POST) — **ковзне вікно 100 запитів / 60 с на IP**:
дозволяємо до 100 одразу, але не подвійний сплеск на межі фіксованих вікон.
Redis TIME та один Lua-script атомарно видаляють старі записи, рахують і додають
новий запит; усі поди мають спільні ключі. Відмова — HTTP 429 з Retry-After в
секундах. X-Forwarded-For не довіряємо: за reverse proxy треба явно налаштувати
trusted proxy, інакше клієнти цього proxy ділитимуть один IP-ліміт.

**Одна прикладна черга `shop-order-work`** отримує ту саму `order.placed` з outbox
HW-22: relay → BullMQ `add` → UPDATE published_at → COMMIT. При збої між add і
COMMIT relay повторить eventId; `jobId=eventId` дає одну задачу. Створення order
не виконує queue.add і не чекає воркера; session middleware окремо читає Redis.
`redis-worker` застосовує
існуючий durable notification-effect та inbox в одній PostgreSQL-транзакції;
RabbitMQ із попередніх ДЗ збережений для регресійних демо, а Compose relay HW-23
використовує BullMQ. Самостійний relay без REDIS_QUEUE_URL зберігає Rabbit fallback.

П'ять спроб, exponential backoff від 1000 мс із jitter 0.5; завершені jobs
зберігаються 24 години, failed — 7 днів, тому removeOnComplete не вимикає дедуп
миттєво. Прибирання вікове й ліниве; воно виконується при наступних завершеннях.
Повтор після видалення jobId або рестарту воркера все одно зупиняє SQL inbox.
Один стабільний `upsertJobScheduler('outbox-sweep-v1', {every: 60000}, …)`
періодично підхоплює pending outbox у цій самій черзі; рестарти не створюють
додаткових schedulers. Використаний актуальний
[Job Schedulers API](https://docs.bullmq.io/guide/job-schedulers/).
Worker connection має `maxRetriesPerRequest: null`, producer — обмежені повтори.

У тому самому Infisical dev/prod, де вже є DB_URL/DB_PASSWORD, додайте
`REDIS_URL` і `REDIS_QUEUE_URL`. Для локального dev значення наведені в Grading,
у Docker адреси — `redis://redis-cache:6379` та `redis://redis-queue:6379`.
У production використовуйте власні credentials/TLS. Нових env-файлів немає:
`.env.example` — тільки контракт; усі чотири demo-скрипти починаються з
`bash scripts/with-secrets.sh dev …`. Наявну обгортку й SKIP_VAULT не змінено.
Live Infisical не перевірений: обліковий запис ще не налаштований.

Демо самоочисні: UUID-префікси Redis і власні SQL fixtures; жодного FLUSHDB,
TRUNCATE чи видалення прикладної черги. Cache-demo рахує SQL у TypeORM logger,
а не виклики cache API, використовує чотири незалежні Redis-з'єднання. Session-demo
робить три HTTP-запити з паузами 1.5/1.1 с і справжнім перезапуском дочірнього
процесу. Rate-demo піднімає два окремі HTTP-процеси. Queue-demo проводить реальний
checkout через outbox, імітує збій relay після add, двічі падає у worker, перевіряє
один committed notification та двічі upsert-ить той самий scheduler; інтервали
500 мс і backoff 100 мс скорочені тільки в ізольованому demo.

Власні прогони **2026-10-24**: ізольований Compose project
`marketplace-hw23-check`, нові volumes, Redis 8.2, PostgreSQL 17. Повний
`docker compose up -d --wait` — exit 0. Усі чотири демо двічі підряд, без ручного
очищення, exit 0. Runtime CONFIG GET підтвердив різні політики двох інстансів.

| Демо | Перший прогін | Другий прогін |
| --- | --- | --- |
| cache | warmed=64, ttl-distinct=41, concurrent=30, db-calls=1, db-calls-warm=0 | ті самі інваріанти, ttl-distinct=39 |
| session | requests=3, sessions=1, in-redis=1, ttl-renewed=1 | так само |
| ratelimit | instances=2, limit=5, requests=20, allowed=5, blocked=15, status=429, retry-after=1 | так само |
| queue | attempts=3, completed=1, added=2, queued=1, schedulers=1, scheduled-runs=2 | так само |

`cache-lru=1`, `cache-maxmemory=1`, `queue-noeviction=1` в обох прогонах.
Перевірено також чужий токен при release лока, один SQL inbox/notification-ефект
після повтору, відсутність demo-ключів після завершення. `npm ci`, `tsc --noEmit`,
check:env і API lint — exit 0 (lint має три попередні warnings). Unit — 44/44,
integration — 17/17, E2E — 13/13, live async — 3/3. Новий `npm run test:redis`
— 2/2: справжній Nest/OpenAPI endpoint читає агрегати, віддає кеш до інвалідації
та поновлює Redis TTL і cookie. Трекнутих env-файлів із живими URL credentials немає.
Окремо перевірено коротку зупинку кожного Redis: кеш віддає SQL-результат під час
збою й знову наповнюється після reconnect; сесія переживає рестарт Redis через
AOF, API та worker відновлюють роботу. Три crash/outbox-демо HW-22 теж exit 0.
GitHub CI має окремий Redis job із двома колами демо та test:redis.

### Виправлення за ревʼю HW-23 (2026-10-28)

Сесії створюються лише на GET /session; звичайні cookie-less запити й невідомі sid
не наповнюють noeviction Redis. POST /orders використовує спільний IP-ліміт
із каталогом і сесіями. Інвалідація карток виконується після COMMIT у checkout,
створенні order та зміні статусу; старий незавершений cache fill не може
перезаписати вже оновлену картку. Live Redis HTTP-тести додатково перевіряють
відсутність нових session keys, інвалідацію після запису, збереження кеша після
rollback/replay, конкурентний старий cache fill і HTTP 429/Retry-After на POST.

Прогін 2026-10-28 на ізольованому marketplace-hw23-review: live Redis HTTP 7/7,
unit 44/44, E2E 13/13, TypeScript build та OpenAPI lint exit 0. Усі чотири демо
exit 0: cache db-calls=1/db-calls-warm=0, warmed=64, ttl-distinct=41; решта
інваріантів збережена. POST-тест навмисно вичерпує 60-секундний бюджет IP
тестового клієнта; запускайте його на окремому стенді після решти HTTP-перевірок.

## Outbox та ідемпотентність

Історичний опис HW-22: транзакції, inbox та crash-демо збережені. У поточному
HW-23 Compose relay використовує BullMQ, як описано вище; наведений нижче Rabbit
transport доступний для регресії й як fallback без REDIS_QUEUE_URL.

Гілка `hw-22`, PostgreSQL + окремий RabbitMQ із Compose. Один COMMIT тепер
містить business order та outbox, а не network publish. Міграція
`TransactionalOutbox1792230000000` створює:

- `outbox`: UUID `id` = стабільний eventId, `aggregate_type`, `aggregate_id`,
  `type`, `payload jsonb`, `created_at`, nullable `published_at`, `attempts`,
  `relay_scope` (production `shop`, ізоляція демо/тестів).
- Частковий `outbox_pending_idx(relay_scope,created_at,id) WHERE published_at IS NULL`.
- `processed_messages(message_id,consumer,processed_at)` із composite PK.

`src/checkout.ts` пише paid order, stock/balance, items, job та outbox через
**той самий transaction-bound manager**. Публічний draft POST `/orders` зберігає
початковий контракт без buyer/payment, але теж атомарно записує order,
`order_requests` та outbox через один `PoolClient`. `enqueueOrder()` формує
явний envelope HW-19 `eventId/type/version/occurredAt/data`, не ORM spread.
Публікації в цих операціях більше немає; `OrderPublisherService` видалений.
Немає також best-effort publish після COMMIT чи залежності HTTP-успіху від брокера.

Idempotency-Key ідентифікує **намір**, не hash тіла: transaction advisory lock
по ключу серіалізує конкуренцію, повтор повертає первинний order/201 з
`Idempotency-Replay: true`, інше тіло з тим самим ключем — 422. Різні ключі
з однаковим тілом створюють два законних замовлення й дві події. Replay нічого
повторно не вставляє в outbox. Fingerprint служить тільки для перевірки
сумісності повтору, не є ключем дедупу. Не видаляйте `order_requests` раніше
узгодженого строку зберігання API-ключів: після видалення старий ключ стане новим наміром.

`outbox-relay` у Compose запускає `src/outbox/relay-main.ts`: polling 250 мс
на порожній вибірці, batch до 5. Один `OutboxRelay` живе весь цикл воркера,
включно з перепідключеннями брокера. `batch()` відкриває транзакцію на одному
з'єднанні й виконує:

```sql
SELECT id,payload FROM outbox
WHERE relay_scope=$1 AND published_at IS NULL
ORDER BY created_at,id LIMIT $2 FOR UPDATE SKIP LOCKED;
-- confirmed publish кожної події, потім:
UPDATE outbox SET published_at=clock_timestamp(),attempts=attempts+1 WHERE id=$1;
```

Lock утримується до COMMIT/ROLLBACK; confirm timeout — 2 с на подію,
тобто до 10 с очікування confirm на batch. Confirm + mandatory/basic.return із HW-19
залишаються: без binding relay не позначить подію published. При помилці
транзакція відкочується, pending row лишається; воркер відновлює канал і повторює
спробу через 1 с. `attempts` рахує успішні та **спостережені** невдалі спроби
(помилки накопичуються в пам'яті й записуються на початку наступного `batch()`
короткою транзакцією з `FOR UPDATE SKIP LOCKED`, до 5 рядків за раз).
Зайняті рядки пропускаються до наступного виклику, опубліковані теж можна дорахувати.
Це не точний ledger доставок: рестарт/SIGKILL втрачає ще не записані спостереження.
Помилка наприкінці batch може повторити
кілька вже опублікованих подій — consumer має дедуплікувати кожну з них.
Readiness marker прибирається при помилці, на старті й при завершенні.

`ORDER BY` задає порядок вибірки, **не** глобальний порядок доставки:
паралельні relay з SKIP LOCKED можуть обганяти один одного. Цей notification
не потребує порядку між замовленнями. Для залежних подій одного aggregate
потрібне окреме partitioning/ordering-рішення. Курсор `id > last_id` не
використовується: видимість визначає COMMIT, а не порядок генерації ID.

Два рівні захисту consumer у `src/async/effect.ts`:

1. Ефект має природний ключ `order_notifications.order_id UNIQUE`:
   `INSERT ... ON CONFLICT(order_id) DO NOTHING` не дублює сповіщення.
2. Inbox `INSERT processed_messages ... ON CONFLICT(message_id,consumer) DO NOTHING`
   і сам ефект виконуються в **одній** `dataSource.transaction`. Помилка після
   inbox INSERT відкочує і позначку, і ефект. PK працює між процесами та після
   рестарту; Set/Map не зберігає оброблені ID. Ручний ack — лише після COMMIT.

У `demo:outbox` використовується повний Nest AppModule на випадковому HTTP-порту
і два реальні POST з тим самим Idempotency-Key. Усі три демо працюють із
справжнім RabbitMQ (інший процес), власними `shop.demo.hw22.<mode>.*` queues,
`relay_scope=hw22.<mode>`, fixtures і advisory lock. Вони самі очищають тільки
свій стан та перевіряють counts у БД/брокері, без TRUNCATE application data.
Production relay обробляє лише `shop`, тому не забирає тестові події.

`demo:crash-write`: in-process fault hook викликається **після успішного
outbox INSERT** і виконує business UPDATE з недопустимим status на тому самому
клієнті транзакції. PostgreSQL CHECK реально відхиляє запис. HTTP отримує 500;
замовлення, ключ і подія відкочуються. Hook не доступний через HTTP чи env;
він увімкнений лише у приватному demo-instance сервісу.

`demo:crash-relay`: обрано дозволений **змодельований обрив — виняток** рівно
після позитивного broker confirm, до UPDATE published_at. Демо перевіряє,
що повідомлення вже є в черзі, а outbox лишився pending. Другий запуск batch
публікує той самий eventId; consumer отримує два повідомлення, застосовує одне.
Це не SIGKILL relay; реальний SIGKILL consumer лишився в HW-19 demo:duplicate.

**Чому не поміняти місцями publish і UPDATE published_at?** Якщо спочатку
закомітити маркер, збій publish залишить «позначено, але не доставлено» — втрату.
Навіть UPDATE перед publish всередині довгої транзакції не усуває невизначеності
зовнішнього publish: broker і PostgreSQL не мають спільного COMMIT. Порядок
confirmed publish → UPDATE → COMMIT допускає повтор, який consumer безпечно
відсікає. Втрата відповіді брокера теж може означати вже здійснену доставку.
Тому гарантія — at-least-once доставка + ідемпотентний ефект = exactly-once
**результат у БД**, не exactly-once доставка від RabbitMQ і не гарантія для email.

Outbox retention: пакетно видаляти тільки `published_at IS NOT NULL` старші
узгодженого replay-вікна (наприклад, 30 днів), після перевірки delivery/consumer
lag та backup. Pending rows не чистити. Inbox зберігати довше максимальної
можливої повторної доставки/replay; природний ключ ефекту лишається незалежно.
Retention тут описаний як операційна політика, автоматичного видалення немає.
Моніторити oldest pending age, depth, attempts та DLQ; невиправний payload може
повторюватись до ручного розбору. Outbox не має FK на orders, щоб службова подія
не зникала каскадно; видалення order до обробки призведе до DLQ, тому такі
видалення слід узгоджувати з життєвим циклом доставки.

Для майбутнього CDC snake_case потребує явних Debezium mappings:
`route.by.field=aggregate_type`, `table.field.event.key=aggregate_id`;
канонічні defaults — aggregatetype/aggregateid. Також потрібно узгодити topic
routing із `shop.events`. CDC у цьому ДЗ не підключений; envelope consumer не змінюється.

Секрети — через незмінений `scripts/with-secrets.sh dev`: `DB_URL`, DB password
та `BROKER_URL` із наявного Infisical-проєкту; нових env-файлів немає.
Налаштованого Infisical тут немає, локальні прогони виконуються штатно з
`SKIP_VAULT=1` і відкритими dev credentials Compose. Production потребує власних
секретів і надійного брокера/зберігання. Команди — у [Grading](#grading).

### Власні результати HW-22

2026-10-17, новий Compose project/volumes, реальні PostgreSQL 17 і RabbitMQ.
Усі три демо двічі підряд, без ручного очищення, exit 0 в кожному.
`demo:crash-write` додатково повторено двічі з реальним CHECK-порушенням
після INSERT outbox. Підсумки обох прогонів однакові:

`demo:outbox`:

```text
requests=2
orders=1
outbox=1
published=1
deliveries=1
effect=1
processed=1
```

`demo:crash-write`:

```text
write-failed=1
orders=0
outbox=0
published=0
deliveries=0
effect=0
```

`demo:crash-relay`:

```text
published=2
deliveries=2
applied=1
effect=1
processed=1
```

Окремо вимкнено RabbitMQ і production relay на власному тестовому стенді:
живий API повернув **201**, outbox залишився pending=1. Після запуску брокера
та relay — published=1, processed=1, effect=1; replay з тим самим ключем
повернув те саме замовлення. Тестові fixtures прибрані, application data не чіпались.

Перевірено tsc, unit 40/40, integration 15/15 (PostgreSQL testcontainers),
E2E 13/13, live async 3/3; старі три HW-19 демо також exit 0.
Інтеграційні тести включають реальний down/up міграції, 12 конкурентних
дублів, rollback після inbox INSERT, природний ключ при видаленій inbox-позначці,
паралельні relay із заблокованим publisher та crash-after-publish/retry.
Тести з PostgreSQL container інжектують publisher для точного бар'єра;
нові demo і live async окремо перевіряють справжній RabbitMQ, не in-memory broker.
API lint exit 0 із трьома попередніми warnings; check:env exit 0.
Async CI job тепер запускає по два кола HW-19 і HW-22. Remote GitHub run
та реальний Infisical не перевірені: потрібні push і налаштований проєкт сховища.

## Async-події через RabbitMQ

Історичний опис HW-19 нижче фіксує стан до outbox. У HW-22 прямий publish
прибрано, ефект доповнено inbox; актуальна поведінка описана вище. Старі
demo:publish/duplicate теж тепер проводять checkout-події через relay.

Гілка `hw-19`. RabbitMQ 4.2 management зафіксований digest у Compose. Bootstrap
(`src/async/bootstrap.ts`) і споживач оголошують durable topic exchange
`shop.events`, quorum work queue `shop.orders.placed` та binding `order.placed`.
Окремий direct DLX `shop.events.dlx` маршрутизує `order.placed.failed` у quorum
`shop.orders.placed.dlq`; робоча черга має `x-dead-letter-exchange`,
`x-dead-letter-routing-key` і `x-delivery-limit=20`. Продюсер не оголошує черг
або binding: він знає лише exchange та routing key.

Критична операція HW-14 `checkout(..., publisher)` в одній транзакції списує
stock і баланс, створює paid order, items та job; **після COMMIT** публікує
`order.placed`. Саме цей шлях викликають `demo:publish` і `demo:duplicate`.
Публічний draft POST `/orders` теж публікує після COMMIT через
`OrderCreationService`, не змінюючи попередній HTTP-контракт. `BROKER_URL`
вмикає HTTP-публікацію (у Compose заданий); без нього старі ізольовані тести
працюють без брокера. Старі HW-14 виклики checkout без publisher збережені
для регресії й самі подій не публікують.

Контракт свідомо сконструйований у `src/async/order-placed.ts`, а не взятий
через spread ORM-сутності. Приклад форми (ID/час тут ілюстративні):

```json
{
  "eventId": "16f8dc68-1cdc-4c28-90dc-b75c51f51b31",
  "type": "order.placed",
  "version": 1,
  "occurredAt": "2026-10-13T17:00:00.000Z",
  "data": { "orderId": "42", "buyerId": "7", "totalCents": "2500" }
}
```

UUID `orders.placed_event_id` і час створення зберігаються в БД: повторна
публікація того самого замовлення не генерує новий eventId. Bigint ID і cents
передаються рядками, без втрати точності JS. Zod перевіряє тип, версію,
UUID, час і межі ID; споживач також звіряє покупця, суму й UUID із committed order.

`ConfirmedPublisher` використовує `createConfirmChannel`, persistent повідомлення,
`mandatory: true`, слухач `return` та `waitForConfirms` з таймаутом 2 секунди.
Позитивний confirm без відповідного binding **не** вважається успіхом: mandatory
return завершує публікацію помилкою. Для HTTP це 503 problem+json після вже
збереженого order; повторюйте POST із **тим самим** Idempotency-Key, щоб
публікувати той самий eventId, а не оформляти друге замовлення.

Ефект споживача — durable запис сповіщення в PostgreSQL `order_notifications`,
а не відправка email. `event_id` — primary key; один
`INSERT ... ON CONFLICT(event_id) DO NOTHING RETURNING event_id` одночасно
застосовує ефект і дедуплікує. `noAck: false`; `ack` тільки після завершення
INSERT (або виявлення durable дубля). Необроблюваний контракт отримує
`reject(message, false)` і потрапляє у DLQ; тимчасова DB-помилка —
`reject(message, true)` з обмеженням повторів quorum delivery-limit.
Set у consumer відстежує лише незавершені Promise, не оброблені eventId.

`prefetch=10` реально виставлений через `channel.prefetch(10)`. Для бюджету
обробки 1 с маємо `10 × 1 с = 10 с < consumer_timeout 1800 с`; виміряні нижче
суми часу п'яти обробок становили 68 і 54 мс (13.6 і 10.8 мс на повідомлення).
Це не гарантія часу при відмові БД: для довгих задач потрібно зменшувати prefetch
та контролювати час/здоров'я consumer. `basic.cancel` чи обрив каналу завершує
процес помилкою, а Compose перезапускає його; healthcheck чекає readiness marker.

Власний прогін 2026-10-13: ізольований чистий Compose-стенд, усі три демо
двічі підряд **без ручного очищення**, exit 0 в кожному. Кожне демо очищує
лише свої `shop.demo.hw19.<mode>.*` черги й fixtures користувачів
`hw19-<mode>-<role>@demo.marketplace.invalid`, не application queues/дані.
Transaction-scoped advisory lock серіалізує повторний запуск того самого demo;
дочірні споживачі самі завершуються. Демо потребують вільних власних demo queues.

`demo:publish`: п'ять подій спочатку накопичились у черзі **без споживача**,
потім окремий процес отримав їх і створив п'ять записів; stock=5, balance=5000.
Підсумки обох прогонів однакові, відрізняється лише processing_ms (68 / 54):

```text
published=5
delivered=5
effect=5
acked=5
dlq=0
prefetch=10
processing_ms=68
```

`demo:dlq`: реально опублікований невалідний контракт, причина прочитана з
broker headers `x-death[0].reason` (fallback `x-first-death-reason`), не підставлена
константою. Після огляду повідомлення залишається в DLQ; наступний прогін сам очищує її.
Обидва прогони:

```text
rejected=1
work=0
dlq=1
dlq-reason=rejected
effect=0
```

`demo:duplicate`: перший **окремий процес** виконав INSERT і повідомив parent
через IPC, але ще не ack; parent завершив його SIGKILL. Новий процес отримав
redelivery того самого eventId і знайшов durable дубль у PostgreSQL.
Обидва прогони:

```text
deliveries=2
effect=1
skipped=1
redelivered=1
consumer_restarts=1
```

**Чому at-least-once, а не exactly-once доставка?** Якщо процес впаде після
ефекту, але перед ack, брокер повторить доставку: це видно як deliveries=2.
At-least-once доставка + ідемпотентний ефект дають exactly-once **результат**
(один запис сповіщення), а не exactly-once доставку від RabbitMQ. Дедуп
переживає рестарт і працює між споживачами завдяки PK у спільній БД.
Для цього конкретного INSERT немає окремої щілини «позначка виконана, ефект ні»:
запис і є ефектом. Якби ефектом був зовнішній email або окрема зміна балансу,
окрема позначка не була б атомарною з ним; потрібні спільна транзакція/
processed_messages чи outbox відповідно, це межа ДЗ #22.

Залишається **щілина DB COMMIT → publish**: confirm не робить PostgreSQL і
RabbitMQ однією транзакцією. Аварія тут може лишити order без події. HTTP replay
допомагає повторити публікацію, але не замінює transactional outbox HW-22;
paid checkout після помилки публікації не можна сліпо виконувати повторно,
бо він не має HTTP Idempotency-Key. DLX у цьому ДЗ використовує стандартну
at-most-once dead-letter передачу: відмова DLQ може втратити poison-повідомлення.
At-least-once dead-lettering quorum потребує додаткової політики
`dead-letter-strategy=at-least-once` **разом** з `overflow=reject-publish`.
Один локальний RabbitMQ вузол і durable quorum queues не є HA-кластером.

Секрети: додайте `BROKER_URL` у **наявний** Infisical dev-проєкт поруч із
`DB_URL`/`DB_PASSWORD`; нових env-файлів немає. Три npm-demo починаються буквально
з `bash scripts/with-secrets.sh dev ...`; обгортка HW-11 не змінена.
У грейдера `SKIP_VAULT=1` передає вже встановлене оточення; локально перевірено
саме цей штатний режим (Infisical-проєкт користувача ще не налаштований).
Compose app/app і dev DB password — відкриті локальні fixtures, не prod-секрети;
для production потрібні власні секрети та broker credentials зі сховища.

Додаткова перевірка `npm run test:async` проти живого Compose:
mandatory return на unmatched routing key та реальний HTTP POST/replay → один
DB effect. `test:integration` також перевіряє 12 конкурентних дублів, повтор
після нового DB connection, видимість COMMIT до publish, rollback без publish
і збереження order при помилці брокера. Старі realtime/E2E тести залишились зеленими.
Підсумок: unit 37/37, integration 12/12 (включно з реальним down/up міграції),
E2E 12/12, live async 2/2, Pact consumer 1/1; tsc, check:env і API lint exit 0
(lint має три попередні warnings). Rabbit management API окремо підтвердив
`prefetch_count=10`, `ack_required=true`, quorum queue та правильний DLX;
трекнутих env-файлів із живими credentials немає.

### Розбір DLQ та async CI

`npm run dlq:drain` — операторський розбір poison-повідомлень, не повторна
публікація і не purge. Після `npm run build`, з тим самим `BROKER_URL` зі сховища
(або з `SKIP_VAULT=1` для локального стенду):

```bash
npm run dlq:drain -- --archive ./dlq-archive --limit 100
# Після demo:dlq можна безпечно перевірити ізольовану demo-чергу:
npm run dlq:drain -- --archive ./dlq-archive --queue shop.demo.hw19.dlq.orders.placed.dlq --limit 1
```

За замовчуванням читається `shop.orders.placed.dlq`; CLI допускає тільки цю
чергу та три HW19 demo-DLQ. `--archive` обов'язковий, limit 1..10000.
Кожна доставка записується окремим JSON: точне тіло у `contentBase64`, properties,
headers (зокрема `x-death`), причина, джерело та час архівації. Після `fsync`
файла, atomic rename з `.partial` та `fsync` каталогу йде ручний ack.
Помилка запису означає exit 1 без ack; закриття каналу повертає повідомлення
брокеру. На успіх друкуються `archived`, `remaining`, `archive`. Обробляється
не більше limit із початкової глибини; якщо `remaining>0`, повторіть команду.

Архів — **частина зберігання даних**, а не disposable `/tmp`: використовуйте
надійний диск/volume і backup, збережіть його до завершення розбору причини.
Нові каталоги/файли створюються з правами 0700/0600. Payload не друкується в лог.
`dlq-archive/` виключений із Git і Docker build context. В іншому каталозі архів
також не слід комітити. При падінні між архівацією й ack можливі два файли
одного повідомлення — групуйте їх за messageId/eventId, не виконуйте повторно
бізнес-ефект без перевірки. Незавершені `.partial` не вважаються архівами.
Після діагностики виправляйте джерело poison, а не повертайте його сліпо в work queue.

У `.github/workflows/contracts.yml` окремий job `async` піднімає RabbitMQ,
bootstrap, API та order-consumer, запускає всі три демо **двічі** і `test:async`.
На помилці збирає діагностику; `if: always()` прибирає лише ізольований CI-стенд.
GitHub-run ще потребує push; локально перевіряються ті самі команди.
Сервіси `rabbit-bootstrap`, `order-consumer`, `bootstrap`, `ops` мають окремі
теги образів: паралельні BuildKit exports більше не перезаписують один `-ops`.

Повторна перевірка 2026-10-17: перший `docker compose up -d --wait` з новим
project `marketplace-hw19-fixes-check`, новими тегами та volumes — exit 0.
Два кола демо дали попередні інваріанти (processing_ms 72 / 99).
Unit 40/40, integration 12/12, E2E 12/12, live async 3/3, tsc і check:env exit 0.
Новий live-тест архівує poison із реальною причиною `rejected`, а при зникненні
каталогу **після доставки** перевіряє відсутність ack та broker redelivery.
CLI теж перевірений: `archived=1 remaining=0`, повтор — `archived=0 remaining=0`;
payload і x-death збережені в архіві. Тестувався лише ізольований demo-DLQ.

## Realtime HW-18

Команди виконуються з `marketplace/` у гілці `hw-18`; потрібні Node.js 22+ та Docker Desktop. Підніміть окремий стенд із чистими volumes, щоб seed-користувачі 1 і 2 володіли відповідно замовленнями 1 і 2. На вже заповненій БД ID можуть відрізнятися: задайте `REALTIME_ORDER_A/B` і `REALTIME_USER_A/B` за фактичними `orders.id/user_id`.

```bash
cd marketplace
npm ci && npx tsc --noEmit
export COMPOSE_PROJECT_NAME=marketplace-hw18
docker compose up -d --build --wait app
curl --fail http://localhost:3000/db-health
```

Compose виконує міграції та seed, а `credentials` генерує випадковий HMAC-ключ `realtime_auth_secret` один раз у named volume. Ключ змонтований read-only в API й зберігається після рестарту. Для локального процесу використовуйте `.env.example` → `.env`, власний `AUTH_SECRET` (32+ символи) або `AUTH_SECRET_FILE`, `npm run build && node dist/main.js`; у dev-режимі `npm run build:watch` компілює зміни через tsc, а `npm run start:dev` в іншому терміналі запускає Node зі спостереженням за `dist`.

Повноцінний login ще поза межами цього ДЗ: токени видає оператор через CLI всередині контейнера, після перевірки існування користувача. Публічного endpoint для їх видачі немає. Формат токена — підписаний HMAC-SHA256 identity payload (`sub`, `aud`, `exp`), строк дії одна година; API перевіряє підпис та строк, а потім звіряє `orders.user_id`. Самого `user_id` у заголовку чи join-повідомленні недостатньо для доступу. Для production ключ надходить із secret-ресурсу або сховища, а identity потрібно інтегрувати з login/IdP.

```bash
export TOKEN_A="$(docker compose exec -T app node dist/realtime/issue-token.js 1)"
export TOKEN_B="$(docker compose exec -T app node dist/realtime/issue-token.js 2)"
```

HTTP-потоки потребують `Authorization: Bearer <token>`; Socket.IO — `auth: { token }`. Анонімний отримує 401 / `connect_error: Unauthorized`; власник іншого замовлення — 403 / join-ack `{ok:false,status:403}`. Токени не передаються у query string. Після закінчення строку дії відкриті WS/SSE-з'єднання закриваються; для продовження потрібен новий токен.

### Події та зміна статусу

```bash
# Термінал 1: потік майбутніх подій (потрібен експорт TOKEN_A у цьому терміналі)
curl -sN --max-time 30 -H "Authorization: Bearer $TOKEN_A" \
  http://localhost:3000/orders/1/events

# Термінал 2: зміна через HTTP, після якої подія з'явиться в терміналі 1
curl --fail-with-body -X PATCH http://localhost:3000/orders/1/status \
  -H "Authorization: Bearer $TOKEN_A" -H 'Content-Type: application/json' \
  -d '{"status":"paid"}'
```

`PATCH /orders/:id/status` викликає `OrderStatusService`: транзакція з `SELECT … FOR UPDATE` перевіряє власника й оновлює статус. Лише після COMMIT сервіс публікує одну подію в `OrderEventsService`; незмінний статус та rollback не створюють події. Операції commit→publish впорядковані для одного замовлення в одному процесі. Це навчальна зміна статусу, а не платіжна операція чи повернення грошей; вона дозволяє повторні переходи між `pending`, `paid`, `shipped`, `cancelled`. GET повертає актуальний статус; тільки `pending` зберігає початкову публічну назву `created`.

Gateway слухає ту саму шину й виконує `server.to('orders:<id>').emit('order.status', event)`. Join підтримує `{order_id:'1'}` або рядок `'1'`; ack `{ok:true,room:'orders:1'}` надходить після перевірки власника та входу в кімнату. SSE фільтрує ту саму подію за order_id:

```text
retry: 1000

id: 1
event: order.status
data: {"order_id":"1","previous_status":"pending","status":"paid","id":1,"occurred_at":"2026-10-07T10:00:00.000Z"}
```

SSE встановлює `text/event-stream`, `Cache-Control: no-cache, no-transform`, `X-Accel-Buffering: no`, heartbeat кожні 15 секунд. ID глобально зростає в межах одного процесу; на реконекті `Last-Event-ID` повертає лише події цього замовлення з більшими ID, потім потік продовжується наживо. Кожне замовлення має окремий ring-buffer на 500 подій: трафік інших замовлень не витісняє його історію. Cursor, що пропустив уже витіснені події саме цього замовлення, повертає 410; некоректний формат — 400. Cursor попереду поточної історії відкриває HTTP 200 без replay та отримує наступні живі події, навіть із меншими ID: після першої події EventSource оновить Last-Event-ID. Після рестарту буфер та нумерація починаються заново, тому для відновлення поточного стану слід перечитати замовлення; довговічна історія потребує persistent event log/outbox.

### Перевірки грейдера

```bash
# Заголовок (curl завершує нескінченний потік через таймаут, exit 28 очікуваний)
curl -sN --max-time 2 -D - -o /dev/null \
  -H "Authorization: Bearer $TOKEN_A" http://localhost:3000/orders/1/events

# Щонайменше чотири реальні зміни за будь-якого початкового статусу
# (лише перший PATCH може виявитися no-op)
for status in pending paid shipped pending cancelled; do
  curl --fail-with-body -s -X PATCH http://localhost:3000/orders/1/status \
    -H "Authorization: Bearer $TOKEN_A" -H 'Content-Type: application/json' \
    -d "{\"status\":\"$status\"}"
done

# На чистому процесі перший пропущений id > 3 (за наведеним порядком — 4)
curl -sN --max-time 2 -H "Authorization: Bearer $TOKEN_A" \
  -H 'Last-Event-ID: 3' http://localhost:3000/orders/1/events

node scripts/realtime-demo.mjs
# A_RECEIVED=1 / B_RECEIVED=0 / exit 0
node scripts/realtime-demo.mjs --same-room
# A_RECEIVED=1 / B_RECEIVED=1 / exit 0

npm run test:realtime
npm run test:e2e
npm test
```

Демо саме отримує токени користувачів через CLI поточного Compose-стенда, підключає два незалежні клієнти, чекає join-ack, виконує PATCH і рахує лише отримані події з повернутим `event_id`. У `--same-room` другий сокет використовує identity власника A, щоб обидва входи були дозволені. Скрипт має обмежені таймаути й сам закриває сокети; неправильні counts або HTTP/join-помилка дають exit 1. Адреса: `REALTIME_URL`, якщо задано; інакше `http://127.0.0.1:$PORT` (PORT за замовчуванням 3000). Наприклад, `PORT=3100 node scripts/realtime-demo.mjs`. Для API поза Compose також задайте `REALTIME_ORDER_A/B`, `REALTIME_TOKEN_A/B`; секрет підпису клієнтам не потрібен.

`test/e2e/realtime.spec.js` працює на PostgreSQL 16 у testcontainer та повному AppModule: обидва прогони реального demo, auth/ownership, ідентичний payload у двох транспортів, replay без дублів, rollback/no-op та конкурентний порядок. Unit-тести перевіряють підробку/прострочення токена і межі буфера. HTTP-контракт нових маршрутів та SSE payload описані в `openapi/openapi.yaml`.

Перевірено 2026-10-07: `npm ci` та `tsc --noEmit` — exit 0; realtime 7/7 (повний E2E 11/11), integration 8/8, unit 35/35, Pact consumer 1/1 та provider verification OK. Docker-стенд пройшов обидва demo: `A_RECEIVED=1/B_RECEIVED=0` і `A_RECEIVED=1/B_RECEIVED=1`, обидва exit 0. Реальний curl показав `Content-Type: text/event-stream; charset=utf-8`, live frame з `id: 7`, `event: order.status`, JSON `status: pending`; після `Last-Event-ID: 3` — ID `4,5,6,7` без дублів. Таблиця trade-offs проходить awk-перевірку (1 роздільник, 7 рядків із `|`), workflow — `actionlint` exit 0.

Перевірено після правок 2026-10-13: realtime 8/8 — включно з HTTP 200 для cursor `999999999` і наступною живою подією з меншим ID; демо в різних кімнатах працює лише з `PORT` на випадковому порту, а `REALTIME_URL` має пріоритет у контрольному прогоні. Unit-перевірка буфера довела, що 501 подія іншого замовлення не витісняє історію першого, а кілька обертів кільця зберігають останні 500 подій без дублів та в правильному порядку.

## Trade-offs: WebSocket vs SSE

| Критерій | WebSocket / Socket.IO | SSE |
| --- | --- | --- |
| Напрям каналу | Двосторонній: клієнт надсилає join та інші повідомлення, сервер пушить події. | Сервер → клієнт; зміна статусу виконується звичайним HTTP PATCH. |
| Реконект / відновлення | Socket.IO реконектиться, але потрібно повторити join; у цьому ДЗ WS не має replay. | EventSource реконектиться та передає Last-Event-ID; наш буфер відновлює пропущені події. |
| Інфраструктура | Проксі має підтримувати HTTP Upgrade; rooms/адаптер потрібно узгоджувати між інстансами. | Звичайний довгий HTTP-response; потрібно вимкнути proxy buffering та налаштувати idle timeout. HTTP/2 зменшує обмеження кількості з'єднань. |
| Ціна на подію | Невеликий бінарний framing WebSocket, додатковий Socket.IO envelope; одне постійне з'єднання. | Текстові поля id/event/data на кожну подію; одне постійне з'єднання, без нового HTTP-запиту на кожен статус. |
| Авторизація браузера | Socket.IO передає token у handshake auth. | Нативний EventSource не має довільних Authorization headers: для продакшну потрібні HttpOnly cookie або fetch-based SSE, як у наших тестах. |

Для односторонніх нотифікацій статусу я залишив би SSE: клієнт змінює дані через HTTP, а сервер передає події з простим cursor-відновленням. WebSocket виправданий, коли з'являться двосторонні команди або інтенсивний обмін. При двох інстансах локальні rooms і SSE-буфери розходяться: Socket.IO Redis adapter поширює WS-події, спільний pub/sub живить SSE на кожному інстансі, а durable event log/outbox із глобальними ID потрібний для replay та захисту від втрати між commit і publish.

Джерела: [Nest gateways](https://docs.nestjs.com/websockets/gateways), [SSE формат та Last-Event-ID](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events).

## Встановлення і запуск

```bash
npm install
```

Перед запуском підготуйте конфігурацію та файл-секрет за інструкцією [Configuration](#configuration). Без обов'язкового `DB_URL` застосунок завершується з помилкою.

Сервер працює на `http://localhost:3000` (порт можна змінити змінною `PORT`).

## Перевірки

```bash
npm run lint:api
npm run bundle:api
npm test
```

Ручна перевірка контракту:

```bash
# Спека вимагає заголовок — 400 application/problem+json
curl -i -X POST http://localhost:3000/orders \
  -H 'Content-Type: application/json' \
  -d '{"items":[{"product_id":"prod-1","quantity":1}]}'

# Порожній масив заборонений схемою — 400 application/problem+json
curl -i -X POST http://localhost:3000/orders \
  -H 'Content-Type: application/json' \
  -H 'Idempotency-Key: demo-1' \
  -d '{"items":[]}'

# Валідне створення — 201
curl -i -X POST http://localhost:3000/orders \
  -H 'Content-Type: application/json' \
  -H 'Idempotency-Key: demo-1' \
  -d '{"items":[{"product_id":"1","quantity":2}]}'
```

Повтор того самого ключа з тим самим тілом повертає ту саму відповідь `201` і `Idempotency-Replay: true`. Повтор ключа з іншим тілом повертає `422 application/problem+json`.

## Тестування HW-16

Потрібні Node.js 22+, запущений Docker; усі команди — з `marketplace/`:

```bash
npm ci && npx tsc --noEmit
npm run test:integration && npm run test:integration
npm run test:e2e
npm run test:contract
npm run verify:provider
```

Перевірено 2026-10-01: integration **8/8 двічі**, E2E **4/4**, consumer **1/1**, provider **has a matching body (OK)**. Jest має `reporters: ['default']`, `maxWorkers: 1`, `watchman: false`; TypeScript компілюється через `tsc` зі справжніми decorator metadata.

Ізоляція: кожен suite створює власний `PostgreSqlContainer('postgres:16-alpine')`, запускає реальні міграції й закриває пул та контейнер. Репозиторії приймають об'єкт із `query()`, тому кожний integration-кейс працює через один Client у BEGIN/ROLLBACK; E2E використовує TRUNCATE між кейсами, бо HTTP-запити мають власні транзакції. UUID-дефолти builders `aUser()` / `aProduct()` усувають конфлікти даних, повторний запуск не потребує очищення вручну.

Покрито ProductsRepository і OrdersRepository (по 4 кейси), FK `23503`, case-insensitive UNIQUE `23505`, JOIN та SUM. E2E створює повний `Test.createTestingModule({ imports: [AppModule] })` без overrides: створення → читання після рестарту застосунку, 404, 400, конкурентний replay та 422. `configureApp()` спільний із production; DB_URL і DB_PASSWORD беруться з URI контейнера до імпорту AppModule, `.env` у тестах не читається.

Consumer `MarketplaceWeb` запитує GET `/products/7` у `MarketplaceAPI`, provider state — `a product with ID 7 exists`. Шлях і JSON-відповідь автоматично звіряються з `openapi/openapi.yaml`; provider stateHandler засіває справжню БД через INSERT ON CONFLICT, а verifier звертається до реального Nest HTTP-сервера. `pacts/*.json` ігноруються Git: `test:contract` генерує їх локально й у CI перед verification.

### Broker і локальний can-i-deploy

Штатний режим цього навчального стенда й CI — `SKIP_VAULT=1`: конфігурація надходить через environment, а `bash scripts/with-secrets.sh dev npm run verify:provider` запускає команду з цими значеннями. Infisical-проєкт ще не налаштовано, тому отримання секретів зі сховища не перевірялося. Для підключення HW-11 збережіть `PACT_BROKER_URL` та `PACT_BROKER_TOKEN` у dev/prod сховищі й приберіть `SKIP_VAULT=1`; та сама обгортка тоді викликає `infisical run`. Це зберігає передбачений завданням шлях через сховище для звичайного запуску з реальними секретами.

Для демонстрації unknown потрібен новий брокер без попереднього prod-тега. Виберіть окремий, ще не використаний COMPOSE_PROJECT_NAME; не видаляйте volumes із потрібними даними. Порти 5432, 6432, 3000 та 9292 мають бути вільними (за потреби змініть `*_PUBLISHED_PORT`).

```bash
export COMPOSE_PROJECT_NAME=marketplace-hw16-demo
docker compose up -d --wait
export PACT_BROKER_URL=http://127.0.0.1:9292
export CONSUMER_VERSION=hw16-20261001 PROVIDER_VERSION=hw16-20261001
export SKIP_VAULT=1
npm run test:contract
curl --fail-with-body -i -X PUT \
  "$PACT_BROKER_URL/pacts/provider/MarketplaceAPI/consumer/MarketplaceWeb/version/$CONSUMER_VERSION" \
  -H 'Content-Type: application/json' \
  --data-binary @pacts/MarketplaceWeb-MarketplaceAPI.json
# HTTP 201; еквівалент із підтримкою env-токена: npm run pact:publish
bash scripts/with-secrets.sh dev npm run verify:provider
# publishVerificationResult: true; providerVersion = PROVIDER_VERSION
npm run pact:can-i-deploy
# очікуваний exit 1: deployable null, unknown 1
curl --fail-with-body -i -X PUT \
  "$PACT_BROKER_URL/pacticipants/MarketplaceAPI/versions/$PROVIDER_VERSION/tags/prod" \
  -H 'Content-Type: application/json' --data '{}'
# HTTP 201; еквівалент: npm run pact:tag-prod
curl --fail-with-body \
  "$PACT_BROKER_URL/can-i-deploy?pacticipant=MarketplaceWeb&version=$CONSUMER_VERSION&to=prod"
npm run pact:can-i-deploy
# exit 0 лише коли summary.deployable === true
```

Реальний локальний прогін 2026-10-01 (`marketplace-hw16-contract`, порт 59292): publish → HTTP 201, verification → exit 0, results published. До prod-тега, exit 1:

```json
{"summary":{"deployable":null,"reason":"There is no verified pact between version hw16-20261001 of MarketplaceWeb and the latest version of MarketplaceAPI with tag prod (no such version exists)","success":0,"failed":0,"unknown":1}}
```

Тег провайдера → HTTP 201; після тега, exit 0:

```json
{"summary":{"deployable":true,"reason":"All required verification results are published and successful","success":1,"failed":0,"unknown":0}}
```

Без `PACT_BROKER_URL` verifier перевіряє локальний згенерований pact без публікації. З URL — читає контракт із брокера та публікує результат. Токен читається лише з `process.env.PACT_BROKER_TOKEN`; локальний compose-брокер без автентифікації слухає тільки loopback і не призначений для публічного розгортання.

### CI та здача

`../.github/workflows/contracts.yml` містить jobs `tests` і `contract`. Job `contract` піднімає PostgreSQL та Pact Broker через `services`, виконує consumer → publish → verify із `publishVerificationResult: true` → `can-i-deploy`. Без GitHub secrets використовується тимчасовий брокер runner-а на 127.0.0.1:9292: спочатку гейт має відмовити, потім Compose розгортає API, перевіряються `/db-health` і `/products/7`, і лише після цього тегується розгорнутий PROVIDER_VERSION та перевіряється позитивний гейт. `prod` тут — демонстраційний тег ізольованого CI-брокера; цей запуск не є деплоєм у зовнішній production. Тимчасовий deployment очищається через `always()`.

Для постійного зовнішнього брокера задайте GitHub secrets `PACT_BROKER_URL` та `PACT_BROKER_TOKEN`. Тоді CI публікує й перевіряє контракт у ньому, а локальні deploy/tag кроки пропускає: `prod` позначає версію, яку ваш production deployment вже успішно розгорнув. Після успішного зовнішнього деплою та healthcheck виконайте `PROVIDER_VERSION=<SHA розгорнутої версії> npm run pact:tag-prod` з URL і токеном цього брокера; без перевіреної сумісності гейт лишається червоним.

Локальний еквівалент перевірено; віддалений GitHub Actions ще потрібно запустити після push. Навчальний CI більше не потребує облікових даних брокера; зовнішній брокер і Infisical потребують ваших налаштувань. Зміни підготовлено у гілці `hw-16`; commit/push/PR потрібно зробити перед здачею посилання в LMS.

Повторна перевірка 2026-10-07: `actionlint` — exit 0; окремий Compose-стенд `marketplace-hw16-review-20261007`, брокер :59412, версія `hw16-review-20261007`: consumer 1/1, publish 201, verification через `SKIP_VAULT=1` — exit 0 з публікацією результату; до тега `deployable: null, unknown: 1` і exit 1. API `/db-health` та `/products/7` — HTTP 200; tag-prod 201; після тега `deployable: true, unknown: 0` і exit 0.

## Configuration

Конфігурація проходить через одну Zod-схему в `src/config/env.schema.ts` і завантажується `ConfigModule.forRoot`. Некоректна або відсутня обов'язкова змінна зупиняє процес до створення сервера. Приклад усіх змінних зберігається в `.env.example`; реальний `.env` і `secrets/` ігноруються Git та Docker.

| Змінна | Обов'язковість | Призначення |
| --- | --- | --- |
| `NODE_ENV` | ні, `development` | Режим виконання |
| `PORT` | ні, `3000` | HTTP-порт, ціле число 1–65535 |
| `DB_URL` | так | PostgreSQL URL без пароля. Сховище Infisical dev/prod → process.env або CI environment; локально `.env` / runtime environment Compose. У тестах URI видає testcontainer. |
| `DB_PASSWORD` | ні | Пароль зі сховища Infisical або CI; якщо відсутній, ORM та HTTP-пул перечитують `DB_PASSWORD_FILE` на кожне нове з'єднання. |
| `DB_PASSWORD_FILE` | ні, `/run/secrets/db_password` | Шлях до файла з паролем БД |
| `AUTH_SECRET_FILE` | ні, `/run/secrets/realtime_auth_secret` | Файл ключа підпису realtime identity; Compose генерує випадковий ключ у credentials volume |
| `AUTH_SECRET` | ні | Env-override ключа підпису, мінімум 32 символи; випадковий у тестах, зі сховища у production |
| `DB_POOL_MAX` | ні, `10` | Максимальний розмір пулу з'єднань |
| `NPLUS1_SIZES` | ні, `5,10` | Щонайменше два різні розміри вибірки, цілі числа 1–10000 через кому |

Перевірка синхронності контракту конфігурації:

```bash
npm run check:env
```

Fail-fast можна перевірити без локального `.env`:

```bash
mv .env /tmp/marketplace.env
env -u DB_URL npm run start
echo $?
mv /tmp/marketplace.env .env
```

Команда завершується з ненульовим кодом і повідомленням, яке містить `DB_URL`.

### Запуск із PostgreSQL

Запуск із чистого клону (потрібні Node.js та Docker Desktop):

```bash
npm run api:up
```

Починаючи з HW-15, сервіс `credentials` створює відсутній пароль у named volume
із публічного dev-прикладу, але не перезаписує наявний після ротації. Той самий
ресурс читають Postgres, PgBouncer, bootstrap та API. `.env` і ручний secret не потрібні.

Перевірка процесу та підключення до БД:

```bash
curl http://localhost:3000/health
curl http://localhost:3000/db-health
```

### Ротація пароля без рестарту

```bash
curl http://localhost:3000/health
bash rotate.sh
curl http://localhost:3000/db-health
curl http://localhost:3000/health
```

`rotate.sh` бере роль і назву БД з `DB_URL` сервісу `app` у результаті `docker compose config --format json` (включно з overrides). Для запуску скрипта потрібні Node.js, OpenSSL і Docker Compose. Скрипт змінює пароль ролі PostgreSQL, оновлює файл-секрет і закриває старі з'єднання. `pg.Pool` перечитує файл для кожного нового з'єднання, тому застосунок продовжує працювати, а `uptime_seconds` не обнуляється.

Runtime-образ містить production-залежності, `dist`, OpenAPI та `.env.example`;
процес працює як `node`. PostgreSQL-клієнт є лише в окремому target `ops`.
У HW-15 секрет зберігається в `db_credentials` volume, змонтованому read-only в API
та PgBouncer. Ротація оновлює пароль і runtime userlist, надсилає SIGHUP пулеру,
не перезапускаючи API. Файли `644` потрібні різним UID усередині контейнерів;
доступ до Docker/volume є привілейованим. Реальні секрети до репозиторію не потрапляють.
Не видаляйте `db_credentials` окремо від `postgres_data`: збережений пароль має
відповідати ролі БД. `docker compose down -v` видаляє обидва volumes і всі дані;
на наступному старті credentials автоматично повертаються до dev-прикладу.

## Auth

HW-24: `POST /auth/login` приймає `{email,password}`, повертає `access_token`,
`refresh_token`, `token_type`, `expires_in`; refresh приймає `{refresh_token}`.
`POST /auth/logout` потребує Bearer access і повертає 204. Паролі зберігаються як
scrypt із випадковою сіллю; користувачі без password_hash не можуть увійти.
Публічної реєстрації та фіксованого адміністративного пароля немає; демо самі
створюють тимчасових користувачів із випадковими паролями.

| Змінна | Джерело | Формат / призначення |
|---|---|---|
| `JWT_PRIVATE_KEY` | сховище Infisical (#11), окремо dev/prod | PKCS8 PEM у base64, ES256 P-256 |
| `JWT_PUBLIC_KEY` | сховище Infisical (#11), окремо dev/prod | SPKI PEM у base64, відповідний public key |
| `JWT_KID` | сховище Infisical (#11) | непорожній ідентифікатор поточного ключа |
| `REFRESH_TOKEN_PEPPER` | сховище Infisical (#11) | мінімум 16 символів, рекомендовано 32 випадкові байти |
| `JWT_PREVIOUS_PUBLIC_KEYS` | оточення, необов'язково | JSON object kid → base64 SPKI для overlap |
| `DB_URL` | compose / оточення | PostgreSQL URL без пароля |
| `DB_PASSWORD` | compose / оточення | пароль локального стенда або runtime credential |

ES256 обрано через асиметричний розподіл довіри: верифікатор із public key не
може виписати собі адміністратора, а P-256 дає компактні підписи. `jose.jwtVerify`
перевіряє підпис, exp, issuer, audience, typ та явний `algorithms: ['ES256']`.
Access живе 10 хвилин. Refresh — 48 випадкових байтів, 30 днів, у БД лише
HMAC-SHA256(token, pepper). Конфігурація ключів перевіряється до AppModule/БД,
без env-файлів і дефолтних ключів. `start` — голий, `start:vault` та всі три демо
йдуть через наявну `with-secrets.sh dev`; `SKIP_VAULT=1` зберігається.

Ротація бере `FOR UPDATE` на сім'ї, позначає старий refresh використаним і видає
нову пару в одному COMMIT. Повтор використаного refresh відкликає всю сім'ю;
401 піднімається **після** COMMIT, щоб не відкотити відкликання. Лог містить
тільки family_id. Клієнт має серіалізувати refresh одним спільним promise;
grace window немає. Два одночасні refresh трактуються як reuse: обидві сторони
втрачають сесію (це додатково перевіряє demo:reuse).

Логаут — дві дії: revoked_at у сім'ї refresh і jti access у денилисті. Обидві
виконуються однією PostgreSQL-транзакцією, без dual write у Redis. Денилист
має expires_at рівно exp JWT; прострочені записи логічно не діють, фізично
видаляються кожні 30 секунд та при logout. Той самий фоновий cleanup
видаляє до 100 завершених сімей за прохід, разом із refresh через ON DELETE
CASCADE. Відкликані сім'ї утримуються 10 хвилин після revoked_at; інші — доки
не спливе expires_at усіх refresh і щонайменше 10 хвилин після створення сім'ї
(це захищає access-only токени realtime CLI). Використані предки не видаляються
окремо, поки живий нащадок: їхній хеш потрібен для reuse detection. Cleanup бере
той самий family lock через FOR UPDATE SKIP LOCKED і пропускає сім'ї, зайняті
refresh/logout. created_at та індекси додає окрема міграція AuthRetention.
Додаткова перевірка стану сім'ї
негайно блокує також попередні access цієї сім'ї після logout або reuse.

Рівень ролі — AuthGuard та ProductWriteGuard: POST /products лише seller/admin.
Рівень власності — GET /orders/:id завантажує ресурс і перевіряє owner у
контролері; owner повертається тим самим JOIN-запитом репозиторію, без
додаткового SELECT. Публічний DTO не містить user_id; список фільтрується в SQL.
Гард не завантажує замовлення.
POST /orders бере userId із перевіреної identity, а idempotency key має простір
імен користувача; підмінити власника через body неможливо. SSE/status/WebSocket
також приймають новий access JWT. Для відкритого realtime-з'єднання exp обмежує
час життя; logout перевіряється при новому HTTP-запиті/підключенні.
Роль у JWT — кеш: розжалуваний адмін зберігає права до exp access (до 10 хвилин),
якщо сім'ю не відкликано; refresh читає актуальну роль із БД.

Overlap-ротація: спочатку роздати новий public key усім верифікаторам, залишивши
старий; потім перемкнути JWT_KID/private/public на нову пару, а старий public
зберігати в JWT_PREVIOUS_PUBLIC_KEYS щонайменше 10 хвилин після останнього
підпису старим ключем. kid вибирає лише ключ із налаштованої мапи, не URL/файл.
Pepper не змінюють під час overlap без окремого плану міграції: його зміна
робить усі наявні refresh непридатними.

Відбитки двох окремо згенерованих локальних кандидатів для dev/prod
(SHA256 від SPKI DER; приватні ключі в репозиторій не потрапляють):

- dev: `eedfcff235c86f4a8f37eee3de9b720f0c2711f709f3d28381aef2a3100b9ee6`
- prod: `8197f88a8cd119697130fb74c982217f8dffb29d016d3066daffa70b1f101cf5`

Це доказ різних згенерованих пар, **не** підтвердження налаштованих оточень:
Infisical-проєкт у цьому workspace ще не налаштовано. Завантаження ключів у
реальні dev/prod і перевірка їхніх відбитків потребують доступу до сховища.
Грейдер генерує власну пару нижче; ці локальні ключі йому не потрібні.

Демо самі виконують міграції, створюють UUID-ізольовані fixtures, піднімають
Nest на вільному порту та закривають сервер і видаляють власні дані у finally.
Обробники SIGINT/SIGTERM також запускають cleanup. Контрактні рядки
`ключ=число` перевіряються assert; порушення → exit ≠ 0.
`demo:auth` додатково перевіряє наявність jti і точний exp у денилисті.

## Grading

HW-29: Node.js 22+, npm і Docker Desktop. Без хмарного акаунта.
Усі наведені команди виконуються з каталогу `marketplace`, де є package.json.
Перший блок копіюється зі свіжого клону (bash):

```bash
cd marketplace
export SKIP_VAULT=1
export OTEL_SERVICE_NAME=marketplace
export OTEL_EXPORTER_OTLP_ENDPOINT=http://127.0.0.1:22918
export PROMETHEUS_URL=http://127.0.0.1:22901
export TRACE_API_URL=http://127.0.0.1:22904
export GRAFANA_ADMIN_USER=admin
export GRAFANA_ADMIN_PASSWORD=hw29-local-demo
export OBS_DB_URL=postgresql://observability:observability@127.0.0.1:22932/observability
npm ci
bash scripts/with-secrets.sh dev docker compose -f observability/compose.yml up -d --wait
npx tsc --noEmit
npm run demo:logs
npm run demo:metrics
npm run demo:trace
```

Для заповненого дашборда в тому самому терміналі:

```bash
npm run build
OBS_PORT=22910 npm run start:observability
```

У другому терміналі (після тих самих export) створіть трафік:

```bash
for i in $(seq 1 100); do
  curl -s http://127.0.0.1:22910/products/1/card >/dev/null
  curl -s http://127.0.0.1:22910/products/999/card >/dev/null
  sleep 0.1
done
curl -s http://127.0.0.1:22910/products/998/card
curl -fsS "$PROMETHEUS_URL/api/v1/query?query=up"
```

Grafana: http://127.0.0.1:22900/d/marketplace-red, логін і пароль з export.
Jaeger: http://127.0.0.1:22904. Зупинення API — Ctrl-C (прибирає власну SQL-схему).
Стек: `bash scripts/with-secrets.sh dev docker compose -f observability/compose.yml down`.
Наявний повний Nest API запускається як раніше через `npm run start:vault`;
для його скрейпінгу задайте `PORT=22910` і наявні DB/auth секрети з HW-24/28.
Локальний демонстраційний API викликає ті самі класи контролера/сервісу/репозиторію,
але має ізольовані SQL fixtures і контрольовані відмови. `/auth/login` викликає
справжні AuthController/AuthService з HW-24; ключі ES256 генеруються лише в пам’яті
процесу, пароль-фікстура випадковий. Інші auth-маршрути тут не монтуються.

### Історичний Grading HW-28


Для здачі ДЗ #28 у LMS використовуйте **[PR #16, гілка hw-28](https://github.com/nickzahornyi/node-pro-course/pull/16)**.
PR #14 — попереднє ДЗ #24; він не містить цієї роботи.

HW-28: Node.js 22+, Docker Desktop, kind, kubectl, Pulumi, Trivy.
На macOS відсутні CLI встановлюються `brew install kind kubectl pulumi trivy`.
Команди зі свіжого клону (термінал bash):

```bash
cd marketplace
export SKIP_VAULT=1
export DB_PASSWORD=hw28-grading-db
export AUTH_SECRET=hw28-grading-realtime-secret-at-least-32-chars
export PULUMI_BACKEND_URL="file://$PWD/.pulumi"
export PULUMI_CONFIG_PASSPHRASE=hw28-grading-state
eval "$(node --input-type=module <<'JS'
import {generateKeyPairSync,randomBytes} from 'node:crypto';
const k=generateKeyPairSync('ec',{namedCurve:'P-256'});
console.log('export JWT_KID=hw28-grader');
console.log('export JWT_PRIVATE_KEY='+Buffer.from(k.privateKey.export({type:'pkcs8',format:'pem'})).toString('base64'));
console.log('export JWT_PUBLIC_KEY='+Buffer.from(k.publicKey.export({type:'spki',format:'pem'})).toString('base64'));
console.log('export REFRESH_TOKEN_PEPPER='+randomBytes(32).toString('base64'));
JS
)"
npm ci
npm --prefix infra ci
(cd infra && npx tsc --noEmit)
printf 'dummy-npm-token' > .npm_token
npm run image:build
npm run demo:image
npm run cluster:up
npm run up
# Однаковий помірний темп для фону і викочування; нуль збоїв не припускаємо.
export LOAD_WORKERS=1
export LOAD_INTERVAL_MS=5
npm run demo:baseline # без зміни Deployment чи ревізії
npm run demo:rollout
npm run demo:pdb
SCAN_MAX=-1 npm run scan    # gate=fail, exit 1 — очікувано
SCAN_MAX=99999 npm run scan # gate=pass, exit 0
# За бажанням: вимір зламаного профілю; наприкінці відновлюється hardened.
ROLLOUT_PROFILE=broken npm run demo:rollout
# Після перевірок:
npm run destroy
npm run cluster:down
```

`up`, `destroy`, `demo:baseline`, `demo:rollout`, `demo:pdb` проходять через наявний
`scripts/with-secrets.sh dev …`; у звичайній роботі `SKIP_VAULT` не задається.
Файловий backend Pulumi обов'язковий, Pulumi Cloud не потрібен. State містить
секрети у зашифрованому вигляді, `.pulumi/` і `.npm_token` ігноруються git та
Docker build context. При втраті passphrase state не відновити.
Попередні HW-26/HW-24/HW-23 команди збережені нижче.

### Попередні перевірки HW-26

```bash
cd marketplace
export SKIP_VAULT=1
export DB_URL=postgresql://marketplace@127.0.0.1:6432/marketplace
export DB_PASSWORD=marketplace-local-password
export STORAGE_ENDPOINT=http://127.0.0.1:22650
export STORAGE_ACCESS_KEY=hw26user
export STORAGE_SECRET_KEY=hw26secretpass
export STORAGE_BUCKET=hw26-files
export STORAGE_REGION=us-east-1
# Тимчасові JWT-ключі лише для локального грейдингу, без файлів із секретами.
eval "$(node --input-type=module <<'JS'
import {generateKeyPairSync,randomBytes} from 'node:crypto';
const k=generateKeyPairSync('ec',{namedCurve:'P-256'});
console.log('export JWT_KID=hw26-grader');
console.log('export JWT_PRIVATE_KEY='+Buffer.from(k.privateKey.export({type:'pkcs8',format:'pem'})).toString('base64'));
console.log('export JWT_PUBLIC_KEY='+Buffer.from(k.publicKey.export({type:'spki',format:'pem'})).toString('base64'));
console.log('export REFRESH_TOKEN_PEPPER='+randomBytes(32).toString('base64'));
JS
)"
npm ci
docker compose up -d --wait storage pgbouncer
npx tsc --noEmit
npm run demo:upload
npm run demo:multipart
npm run demo:multipart
npm run demo:cdn
```

Це мінімальний стек для HW-26: SeaweedFS S3 та PostgreSQL. `docker compose up -d --wait`
піднімає також повний попередній стек; JWT змінні потрібно експортувати до запуску.
`--wait` обов'язковий. Демо самі застосовують міграції, створюють приватний бакет,
запускають справжній API на вільному порту й прибирають свої процеси та записи.
Потрібні Node.js 22+, Docker Desktop, порти 5432, 6432, 22650.
На наявному volume після ротації задайте поточний DB_PASSWORD.

### Попередні перевірки HW-24

```bash
cd marketplace
export SKIP_VAULT=1
export DB_URL=postgresql://marketplace@127.0.0.1:6432/marketplace
export DB_PASSWORD=marketplace-local-password
# Одноразова ES256 пара; жодного готового приватного ключа в README.
node --input-type=module <<'JS'
import {generateKeyPairSync,randomBytes} from 'node:crypto';
import {writeFileSync} from 'node:fs';
const k=generateKeyPairSync('ec',{namedCurve:'P-256'});
writeFileSync('/tmp/hw24-grader-private.b64',Buffer.from(k.privateKey.export({type:'pkcs8',format:'pem'})).toString('base64'),{mode:0o600});
writeFileSync('/tmp/hw24-grader-public.b64',Buffer.from(k.publicKey.export({type:'spki',format:'pem'})).toString('base64'));
writeFileSync('/tmp/hw24-grader-pepper',randomBytes(32).toString('base64'),{mode:0o600});
JS
export JWT_KID=grader
export JWT_PRIVATE_KEY="$(cat /tmp/hw24-grader-private.b64)"
export JWT_PUBLIC_KEY="$(cat /tmp/hw24-grader-public.b64)"
export REFRESH_TOKEN_PEPPER="$(cat /tmp/hw24-grader-pepper)"
npm ci
docker compose up -d --wait
npx tsc --noEmit
npm run demo:auth
npm run demo:reuse
npm run demo:rbac
# Повторний прогін тих самих команд не потребує очищення.
```

Для auth-демо достатньо `docker compose up -d --wait pgbouncer` замість повного
стеку. DB credentials вище відповідають свіжому dev volume; після ротації
використовуйте поточний пароль. Vault-шлях: збережіть чотири JWT/pepper змінні
з таблиці Auth у наявному Infisical dev/prod, потім `unset SKIP_VAULT` і
`npm run start:vault`. Перед голим запуском без ключів `npm run start` має
завершитися самостійно з повідомленням JWT_PRIVATE_KEY та інших відсутніх змінних.

### Попередні перевірки HW-23

`cd marketplace` — перша команда після клону репозиторію; усі команди нижче виконуються в цьому каталозі з `package.json`.

Поточний HW-23: Node.js 22+, Docker Desktop; вільні порти 5432, 6432, 3000,
6379, 6380, 5672, 15672 і 9292. Порти Redis не належать діапазону лекції 22300–22399.
На свіжому клоні:

```bash
cd marketplace # лише якщо ви ще в корені репозиторію
npm ci
docker compose up -d --wait
export DB_URL=postgresql://marketplace@127.0.0.1:6432/marketplace
export DB_PASSWORD=marketplace-local-password
export REDIS_URL=redis://127.0.0.1:6379
export REDIS_QUEUE_URL=redis://127.0.0.1:6380
export SKIP_VAULT=1 # у грейдера немає доступу до Infisical
npx tsc --noEmit
npm run demo:cache
npm run demo:session
npm run demo:ratelimit
npm run demo:queue
# Повторіть чотири демо без ручного очищення.
```

Compose сам збирає образи, генерує dev credentials у named volume, запускає
міграції/seed до API, чекає healthchecks обох Redis і запускає BullMQ worker.
`--wait` обов'язковий. Кожне демо саме компілює TypeScript. Для окремого чистого
стенду задайте `COMPOSE_PROJECT_NAME=marketplace-hw23`; старі volumes не видаляйте,
якщо там потрібні дані або вже ротований пароль.

Redis-порти можна змінити через `REDIS_CACHE_PUBLISHED_PORT` і
`REDIS_QUEUE_PUBLISHED_PORT`; тоді змініть порти REDIS_URL/REDIS_QUEUE_URL відповідно.
Інші overrides: DB_PUBLISHED_PORT, PGBOUNCER_PUBLISHED_PORT, APP_PUBLISHED_PORT,
BROKER_PUBLISHED_PORT, RABBITMQ_MANAGEMENT_PUBLISHED_PORT, PACT_BROKER_PUBLISHED_PORT.
DB_URL указує на PgBouncer (6432), без пароля; DB_PASSWORD береться з dev Compose.
Якщо потрібні тільки чотири демо без повного стеку:

```bash
docker compose up -d --wait redis-cache redis-queue pgbouncer
npm run build
npm run migrate
# Далі ті самі demo:* і змінні вище; seed не потрібний.
```

Регресія попередніх ДЗ на повному стенді:

```bash
export BROKER_URL=amqp://app:app@127.0.0.1:5672
npm run demo:outbox
npm run demo:crash-write
npm run demo:crash-relay
npm run demo:publish
npm run demo:dlq
npm run demo:duplicate
npm run test:async
npm run test:redis
npm test
npm run test:integration
npm run test:e2e
npm run check:env
npm run lint:api
```

GitHub workflow знаходиться у корені Git-репозиторію:
`../.github/workflows/contracts.yml`, із `working-directory: marketplace`.
Наступні інструкції збережені для регресії попередніх ДЗ;
[Realtime HW-18](#realtime-hw-18) та [Тестування HW-16](#тестування-hw-16).

Потрібні Node.js 22+ і Docker Compose з підтримкою `--wait`.
Після клону перейдіть у каталог сервісу: `cd marketplace`.
Використовуйте чистий volume: **не запускайте db/schema.sql або db/seed.sql HW-12
перед ORM-міграцією**. Для ізоляції від попередніх ДЗ можна задати
`export COMPOSE_PROJECT_NAME=marketplace-hw15` перед командами нижче.
Порти 5432 (Postgres, лише діагностика), 6432 (PgBouncer), 3000 (API) мають бути
вільними. Overrides: `DB_PUBLISHED_PORT`, `PGBOUNCER_PUBLISHED_PORT`, `APP_PUBLISHED_PORT`.
Порт у `DB_URL` має відповідати `PGBOUNCER_PUBLISHED_PORT`, не прямому Postgres.

Мінімальний HW-15 шлях (Node.js 22+, Docker; локальні psql/pg_dump/npm ci не потрібні):

```bash
export DB_URL=postgresql://marketplace@127.0.0.1:6432/marketplace DB_PASSWORD=marketplace-local-password
export SKIP_VAULT=1    # у грейдера немає доступу до сховища
docker compose up -d --wait
bash scripts/with-secrets.sh dev bash scripts/backup.sh
bash scripts/with-secrets.sh dev bash scripts/restore-drill.sh
```

Compose збирає образи, створює dev-секрет, чекає PgBouncer, виконує всі міграції
та ідемпотентний seed через одноразовий `bootstrap`, потім запускає API.
Скрипти самі не викликають сховище: голий `bash scripts/backup.sh` / `restore-drill.sh`
після export також працює. Restore офлайн: бере останній завершений локальний дамп,
а не поточний стан source DB. Основний шлях — обгортка Infisical вище.

Повний regression-прогін попередніх ДЗ:

```bash
npm ci && npx tsc --noEmit
docker compose up -d --wait
export DB_URL=postgresql://marketplace@127.0.0.1:6432/marketplace DB_PASSWORD=marketplace-local-password
export SKIP_VAULT=1    # у грейдера немає доступу до сховища
npm run build
npm run migrate
npm run migrate:show
npm run check:indexes
npm run migrate:revert
npm run migrate
npm run seed && npm run seed
docker compose exec -T db psql -X -U marketplace -d marketplace -c 'SELECT (SELECT count(*) FROM users) AS users, (SELECT count(*) FROM products) AS products, (SELECT count(*) FROM orders) AS orders, (SELECT count(*) FROM order_items) AS order_items;'
npm run demo:nplus1
npm run report
npm run check:env
npm run demo:race
npm run demo:workers
npm run demo:retry
npm test
npm run test:concurrency
```

Очікуються `[X] InitialMarketplace…`, `[X] CheckoutQueue…` і `[X] ObservableJobProcessing…`, а після обох seed — `10 users`, `10 products`,
`10 orders`, `20 order_items`. `migrate:revert` відкочує останню міграцію:
спочатку видаляє `outbox` і `processed_messages` (HW-22),
наступний видаляє `order_notifications` і `orders.placed_event_id` (HW-19),
наступний видаляє `order_requests` (HW-16), наступний повертає старий CHECK `processed = 1`, наступний revert видаляє jobs і balance_cents,
ще один — таблиці HW-13. Якщо є `processed > 1`, revert CHECK-міграції відмовить без втрати
діагностичних лічильників; такі записи потрібно спочатку дослідити.
Виконуйте revert лише на тестовій БД: дані відкочених структур буде втрачено.
Грейдер не потребує `.env`, `.secrets/`, CLI Infisical або ручного створення secret.
База використовує публічний dev-пароль із `db/db_password.example`, змонтований
у Postgres як `POSTGRES_PASSWORD_FILE`. Усі мережеві підключення все одно проходять
парольну автентифікацію. API і ORM підключаються через PgBouncer.

## Data layer ops

Конфіг у `pgbouncer/pgbouncer.ini`: transaction mode, 5 backend connections на
пару user/database, до 200 клієнтів, admin user `marketplace`. У dev це та сама роль,
що й застосунок; production потребує окремих least-privilege ролей і захищеної мережі.
Порт 6432 опублікований лише на loopback. У `.env.example` URL указує на PgBouncer.
У **Infisical dev і prod потрібно оновити існуючий `DB_URL`** на endpoint пулера
(dev host-процеси: `127.0.0.1:6432`, Compose: `pgbouncer:6432`; prod — реальний DNS
пулера). Пароль той самий, нових env-файлів немає. Live сховище недоступне в цьому
середовищі, тому його значення автоматично не змінювалися.

Transaction mode повертає backend connection у пул після COMMIT/ROLLBACK і дозволяє
50 клієнтам race ділити 5 з'єднань. За межами однієї транзакції не можна покладатися
на session `SET`, `LISTEN`, session advisory locks або тимчасові таблиці зі збереженням
рядків між транзакціями. Використовуйте `SET LOCAL`, transaction advisory locks та
окремий session/direct endpoint для session-залежних задач. SQL `PREPARE/EXECUTE`
не стає безпечним від transaction pooling; protocol-level named statements підтримує
`max_prepared_statements=200` у PgBouncer 1.25.2. Наш pg/TypeORM не задає query `name`.
Неактивний `server_reset_query = DISCARD ALL` прибрано; `server_reset_query_always`
не вмикається. Конфіг не обіцяє очищення session-state між транзакціями.
Джерела: [режими й обмеження](https://www.pgbouncer.org/features.html),
[конфігурація](https://www.pgbouncer.org/config.html).

Перевірка з хоста, якщо встановлений psql:

```bash
PGPASSWORD=marketplace-local-password psql -h 127.0.0.1 -p 6432 -U marketplace -d marketplace -c 'SELECT 1'
PGPASSWORD=marketplace-local-password psql -h 127.0.0.1 -p 6432 -U marketplace -d pgbouncer -c 'SHOW POOLS'
```

Без локального psql: `docker compose exec pgbouncer sh -c 'PGPASSWORD=$(cat /run/secrets/db_password) psql -h 127.0.0.1 -p 6432 -U marketplace -d pgbouncer -c "SHOW POOLS"'`.

Backup: команда з Grading друкує абсолютний шлях до датованого `.dump` у `backups/`
на хості (gitignored). Змінити destination можна через `BACKUP_DIR=/absolute/path`.

Backup підтримує як URL пулера, так і прямий Postgres: наприклад,
`DB_URL=postgresql://marketplace@127.0.0.1:5432/marketplace bash scripts/backup.sh`.
Для нестандартних портів використовуються `PGBOUNCER_PUBLISHED_PORT` і
`DB_PUBLISHED_PORT` із Compose; застосунок продовжує працювати через пулер.

Retention запускається лише після успішного backup: `BACKUP_RETENTION_DAYS=7`
за замовчуванням (додатне ціле, можна змінити через environment/сховище).
Завершені bundle старші за N днів за manifest.createdAt видаляються безповоротно;
найновіший та щойно створений зберігаються завжди. `.partial-*`, symlinks,
невалідні/неповні bundle та сторонні каталоги не видаляються. Список видалених
імен друкується в stderr (у cron — backup.log). Невдалий backup нічого не прибирає.
Retention не замінює моніторинг диска: неповні артефакти потребують ручного огляду.

Ops-образ містить pg_dump/pg_restore 17. `pg_dump -Fc --snapshot=...` використовує
snapshot, утримуваний окремою READ ONLY REPEATABLE READ транзакцією; з нього ж
читаються контрольні count і sum. Тому concurrent checkout не дає хибного mismatch.
Поруч лежить manifest із контрольними значеннями, розміром і SHA-256. Незавершені
бекапи лишаються прихованими `.partial-*` та не потрапляють у drill; звичайна помилка
прибирає staging. Дамп проходить `pg_restore --list` перед публікацією.
Джерело механіки snapshot: [PostgreSQL pg_dump](https://www.postgresql.org/docs/17/app-pgdump.html).

Restore-drill вибирає останній bundle за UTC-часом і перевіряє checksum **до** запуску
Postgres. Далі створює унікальний container і новий volume, перевіряє порожню public
schema, виконує `pg_restore --no-owner --no-acl --single-transaction --exit-on-error`,
порівнює counts усіх п'яти доменних таблиць і суми orders.total_cents, users.balance_cents,
products.stock. Друкує MATCH лише при рівності; помилки дають exit != 0.
Контейнер має `--network none`, без опублікованих портів; trust застосовується лише
до цього ізольованого disposable Postgres. У finally видаляються лише створені ним
container/volume; source DB і backup ніколи не видаляються. SIGINT/SIGTERM теж
запускають cleanup (SIGKILL/збій Docker потребує ручного прибирання ресурсів з label
`marketplace.restore-drill=true` для volume). JSON-протокол зберігається біля дампу.

`npm run test:ops` (після `npm ci`, зі змінними Grading) перевіряє backup, два drill,
навмисний mismatch, зіпсований checksum і відсутність залишених drill-volumes.
Поточний ops-runner призначений для локального Compose і не приймає query-параметри
URL; production TLS/certificate mounts потрібно налаштувати окремо, а не вважати
перевіреними цим локальним drill.

`backup.cron`: щодня о 02:00 у timezone cron-хоста. Перед встановленням замініть
шлях `/absolute/path/marketplace`, задайте PATH для node/docker/infisical і machine
identity Infisical для користувача cron. Файл не встановлює cron автоматично.
Розрахунковий RPO — до 24 годин за умови успішних щоденних backup; пропуски
збільшують його. Це не PITR і не offsite disaster recovery: локальний диск не захищає
від втрати хоста. Виміряний RTO та розмір — у `RESTORE-DRILL.md`.

Dev `bootstrap`/seed і публічний bootstrap-пароль — лише для курсового Compose.
Production deployment не повинен автоматично запускати seed: міграції виконуються
окремим job, credentials/TLS постачаються сховищем. Backup/drill не копіюють ролі,
tablespaces чи секрети — це логічний дамп однієї бази, не повний backup кластера.

## Конкурентність

HW-14 додає `checkout` у `src/checkout.ts`, чергу `jobs` і `users.balance_cents`
міграцією `CheckoutQueue1790110000000`. `synchronize` залишається `false`.
Це data-layer операція; старий демонстраційний HTTP API із HW-1 не переведений
на PostgreSQL. Демо викликають саме транзакційний checkout, без HTTP і без черги
на рівні застосунку: усі 50 Promise запускаються одразу, очікування в пулі БД допустиме.

Обрано atomic UPDATE, а не попередній SELECT FOR UPDATE: для одного товару
`UPDATE ... SET stock = stock - quantity WHERE stock >= quantity RETURNING price_cents`
одночасно перевіряє залишок, блокує рядок і повертає актуальну ціну. Баланс
списується аналогічно з умовою достатності коштів. В одному `db.transaction`
через один manager виконуються обидва UPDATE, INSERT order, items і job.
UPDATE і INSERT order використовують QueryBuilder із `.returning()` та `result.raw`,
без залежності від різних форм результату `manager.query()` для цих операцій.
Будь-яка помилка відкочує все; гроші обчислюються через BigInt, без float.
Для майбутнього multi-product checkout потрібен однаковий порядок блокування товарів.

Результати реального прогону PostgreSQL 17 (2026-09-23, пул 10):

| Перевірка | Результат |
| --- | --- |
| `demo:race` | 50 спроб, 10 успішних, stock 0, від'ємних залишків 0 |
| Атомарність гонки | 10 orders, 10 items, 10 jobs; баланс 1000000000 → 999999000 |
| `demo:workers` | 12 задач, 3 воркери по 4; двічі 0; 458.1 мс проти послідовних 1200 мс |
| `demo:retry` | 1 повтор після 40001; баланс 1000 + 100 + 200 = 1300 |

Повторний acceptance-прогін у чистій копії без `node_modules`, `dist`, `.env`
і секретів, на новому Docker volume: `npm ci`, `tsc --noEmit`, міграції,
seed двічі й усі три демо пройшли. Workers: 447.0 мс; при пулі 2 — 665.5 мс.
Race при пулі 50 також дав рівно 10 успіхів. Перевірено 30 тестів без БД,
6 інтеграційних, down/up нової міграції та відсутність schema drift TypeORM.

Кожне демо створює власного UUID-користувача і тестовий товар, а після assertions
видаляє лише свої дані. Тому повторні запуски незалежні й не поповнюють stock
існуючих товарів. Покупець race має завідомо надлишковий баланс; нові користувачі
звичайного seed також отримують 1000000000 копійок. У реальних користувачів після
міграції баланс 0: міграція не вигадує кошти.

Воркер тримає `FOR UPDATE SKIP LOCKED` і транзакцію до завершення обробки;
`result`, `status=done` і `processed=processed+1` комітяться разом. Порожня вибірка
перевіряється окремим читанням pending: якщо задачі заблоковані іншими воркерами,
воркер чекає та пробує знову. Для цього використано `EXISTS (SELECT 1 ... LIMIT 1)`,
а не підрахунок усіх pending. Це drain-worker для поточної черги, не постійний daemon.
Міграція `ObservableJobProcessing1790550000000` дозволяє `processed >= 1` для done:
захист від повторної обробки забезпечує worker, а не CHECK. Негативний інтеграційний
тест навмисно встановлює `processed=2` і перевіряє, що метрика повторів дорівнює 1.
Обробка демо — імітація 100 мс та запис чека в БД. Гарантія одного committed
результату не поширюється автоматично на зовнішній SMTP/HTTP: для реальної відправки
потрібні ідемпотентний одержувач або outbox. Після rollback callback може виконатися знову.

Retry ловить **тільки 40001 (serialization failure) і 40P01 (deadlock)**: це
конфлікти транзакцій, для яких повтор із новими читаннями має сенс. Бізнес-відмови,
порушення constraints та мережеві помилки не повторюються — останні можуть мати
невідомий результат COMMIT. Повторюється весь `REPEATABLE READ` callback,
максимум 5 спроб, exponential backoff 10–500 мс із jitter. Демо бар'єром змушує
дві перші транзакції прочитати однаковий snapshot, тому 40001 не залежить від удачі.
Для workers/retry потрібно `DB_POOL_MAX >= 2` (типове значення 10).

`npm test` перевіряє retry-коди й ліміт спроб без БД.
`npm run test:concurrency` на мігрованій БД перевіряє rollback при нестачі коштів,
товару, помилці INSERT order/job, спільний баланс для різних товарів і повторне
підхоплення задачі після падіння воркера. Усі DB-команди використовують наявний
`scripts/with-secrets.sh dev`; нових env-файлів немає. Live Infisical не перевірений,
оскільки облікового запису ще немає; acceptance виконується через `SKIP_VAULT=1`.

Формат здачі: PR із гілки `hw-14`, посилання на PR у LMS.

## HW-13: entities та міграції

`src/entities/` містить усі чотири таблиці та двосторонні relations; `OrderItem` —
явна join-entity з кількістю й ціною на момент покупки. `synchronize: false`,
`migrationsRun: false`: тільки явний `npm run migrate` змінює схему.
Збірка виконується `tsc` з `emitDecoratorMetadata`; ORM CLI працює з `dist/data-source.js`.

У HW-12 гроші були `numeric` в основних одиницях. Відповідно до нової умови HW-13
вони представлені цілими копійками: `price_cents`, `total_cents`, `unit_price_cents`
типу PostgreSQL `bigint`. Тип зберігає початковий діапазон сум; у TypeScript він
має тип `string`, обчислення seed використовують `BigInt`, а агрегати повертаються
десятковими рядками. `number`/float-трансформерів для грошей немає.
Початкова міграція розрахована на порожню БД; це не in-place конвертація даних HW-12.

Міграцію `1789797879157-InitialMarketplace.ts` реально згенеровано командою:

```bash
npm run build
npm run migration:generate -- src/migrations/InitialMarketplace
npm run build
```

Це опис походження, а не команда повторного встановлення: готова міграція вже в репо.
Після рев'ю в up/down додано чотири PostgreSQL-індекси, які генератор не описує
повністю: UNIQUE lower(email), lower(name), covering user/date та partial pending.
У entities вони позначені `@Index(..., { synchronize: false })`, щоб генератор
не намагався переробляти їх; два звичайні FK-індекси описано через `@Index` із колонками.
`npm run check:indexes` звіряє ці чотири індекси з каталогом PostgreSQL: таблицю,
UNIQUE, вирази, порядок і напрям ключів, INCLUDE, предикат та валідність.
`npm run migration:generate` запускає цю перевірку перед генератором і зупиняється
при дрейфі; для порожньої БД перевірку пропущено. Прямий CLI TypeORM цієї перевірки
не має. Після міграцій запускайте `check:indexes`; при навмисній зміні індексів
оновлюйте міграцію та контракт у `src/index-contract.ts` разом.
Решта NOT NULL, CHECK, identity, timestamptz, FK і UNIQUE(order_id, product_id)
збережена зі схеми HW-12. down видаляє індекси, FK та таблиці у зворотному порядку.

### Політика видалення

`RESTRICT` на products → seller, orders → user, order_items → product захищає
посилання на користувачів і товари в історії. `CASCADE` на order_items → order
видаляє залежні позиції, коли дозволено видалити саме замовлення; позиції без
замовлення не мають сенсу. Бізнес-заборона видалення оплачених замовлень належить
майбутній транзакційній логіці, а не автоматичному ORM cascade-save.

### N+1: список замовлень із позиціями та товарами

Демо вмикає `logging: ['query']` і друкує весь SQL. Виміряно на детермінованому seed
(по дві позиції на замовлення):

| Кількість замовлень N | Наївно: 1 + N + 2N | leftJoinAndSelect |
| --- | --- | --- |
| 5 | 16 | 1 |
| 10 | 31 | 1 |

Лічильник скидається після ініціалізації з'єднання, перед кожним способом завантаження.
LIMIT застосовується до підзапиту ID замовлень, а не до рядків JOIN: усі позиції
залишаються в результаті. Демо перевіряє повну рівність графів і стабільність одного
SQL-запиту при збільшенні N; кешування вимкнене. `relationLoadStrategy: 'query'`
тут не використовується.

Розміри можна змінити: `NPLUS1_SIZES=2,7,10 npm run demo:nplus1`.
Для подвоєного набору: `NPLUS1_SIZES=10,20 npm run demo:nplus1`.
Потрібна БД із щонайменше найбільшим указаним числом замовлень: демо завершується
помилкою при нестачі, а не підміняє запитаний N фактичним розміром seed.

### Repository чи QueryBuilder

Repository використовуємо для простого пошуку, CRUD і завантаження entities за
відомими полями. QueryBuilder — коли потрібні явні JOIN, агрегати, GROUP BY або
контроль пагінації графа; звіт у `src/report.ts` групує сплачений/відвантажений
виторг за продавцем через `createQueryBuilder().getRawMany()`, що не виражається `find()`.
Виторг рахується з історичного `unit_price_cents`, не з поточної ціни товару.

### Infisical: основний шлях

У попередньому ДЗ використовували файлові секрети, тому Infisical додається тут.
Реальний проєкт Infisical користувач ще не створив: live-доступ не перевірений.
Шлях грейдера `SKIP_VAULT=1` перевіряється незалежно від сховища.

1. Встановіть [Infisical CLI](https://infisical.com/docs/cli/overview), створіть проєкт
   та оточення `dev`/`prod`. Додайте `DB_URL` без пароля і `DB_PASSWORD` у кожне
   оточення (для dev значення наведені у Grading; для prod — власна БД).
2. Виконайте `infisical login` або використайте machine-identity token.
3. Створіть локальний файл credentials:

```bash
mkdir -p .secrets
cp scripts/infisical.env.example .secrets/infisical.env
chmod 700 .secrets
chmod 600 .secrets/infisical.env
```

Вкажіть власний `INFISICAL_PROJECT_ID` у файлі; за потреби `INFISICAL_TOKEN`.
`.secrets/` виключена і з Git, і з Docker build context. У DataSource немає dotenv
та зашитих креденшелів: `validate(process.env)` перевіряє конфігурацію з обгортки.
ORM використовує пароль зі сховища; за відсутності `DB_PASSWORD` збережено
async callback для файлового секрету з ДЗ №11.

```bash
unset SKIP_VAULT
npm run build
npm run migrate
npm run seed
```

Усі шість DB-команд починаються з `bash scripts/with-secrets.sh dev ...`.
Для prod приклад: `bash scripts/with-secrets.sh prod npx typeorm migration:show -d dist/data-source.js`.
Обгортка виконує [infisical run](https://infisical.com/docs/cli/commands/run);
у CI `SKIP_VAULT=1` перевіряється після відокремлення аргументу dev і до читання credentials.

## HW-12: дата-шар та оптимізація

Архівний SQL-стенд: застосовуйте на окремому volume, не поверх ORM-схеми HW-13.

Після клонування гілки `hw-12` перейдіть у `marketplace/` (проєкт знаходиться
в підкаталозі репозиторію). Потрібен запущений Docker із Compose; локальні Node.js,
psql та `.env` для SQL-стенда не потрібні. Головна таблиця — `orders` (200 000 рядків).
User stories і рішення: [ADR-001](db/ADR-001.md).

Підняти базу (один рядок, працює на свіжому клоні):

```bash
sh scripts/db-up.sh
```

Підключитись і перевірити доступ (один рядок, очікується `1`):

```bash
docker compose exec -T db psql -X -v ON_ERROR_STOP=1 -U marketplace -d marketplace -Atc 'SELECT 1'
```

Скрипт створює відсутній secret із `db/db_password.example`; наявний пароль не
перезаписує. Нова БД ініціалізується окремим read-only bootstrap-секретом із
`db/db_password.example`. Реальний пароль після ротації зберігається у volume;
після видалення volume поверніть runtime secret до прикладу. Нових реальних env-файлів у git немає.
DB_URL застосунку вказує на цю саму БД `marketplace` у Compose; у prod значення
задається у середовищі розгортання через існуючу Zod-схему.

Повний цикл на чистому volume (перша команда видаляє локальні дані цього Compose-проєкту):

```bash
docker compose down -v
sh scripts/db-up.sh
docker compose exec -T db psql -X -v ON_ERROR_STOP=1 -U marketplace -d marketplace < db/schema.sql
docker compose exec -T db psql -X -v ON_ERROR_STOP=1 -U marketplace -d marketplace < db/seed.sql
docker compose exec -T db psql -X -U marketplace -d marketplace -Atc "SELECT count(*) FROM information_schema.table_constraints WHERE constraint_type='FOREIGN KEY' AND table_schema='public'; SELECT count(*) FROM orders;"
for n in 1 2 3; do docker compose exec -T db psql -X -v ON_ERROR_STOP=1 -U marketplace -d marketplace -c "EXPLAIN (ANALYZE, BUFFERS) $(cat db/queries/q$n.sql)"; done
docker compose exec -T db psql -X -v ON_ERROR_STOP=1 -U marketplace -d marketplace < db/indexes.sql
docker compose exec -T db psql -X -U marketplace -d marketplace -c 'ANALYZE;'
for n in 1 2 3; do docker compose exec -T db psql -X -v ON_ERROR_STOP=1 -U marketplace -d marketplace -c "EXPLAIN (ANALYZE, BUFFERS) $(cat db/queries/q$n.sql)"; done
docker compose exec -T db psql -X -U marketplace -d marketplace -c 'SELECT indexrelname, idx_scan FROM pg_stat_user_indexes WHERE idx_scan = 0;'
```

Очікується 4 FK; кожен план до індексів містить Seq Scan, після — індексний вузол
без Seq Scan. `indexes.sql` додає один covering, один partial та один expression індекс.
Початкова схема окремо забезпечує UNIQUE на `lower(email)` і містить індекси
`products.seller_id` та `order_items.product_id` для перевірок зовнішніх ключів.
q1 вибирає замовлення за березень 2026; q3 шукає товар за `lower(name)`.
Фактичні плани й час виконання: [OPTIMIZATIONS](db/OPTIMIZATIONS.md).
Схема й seed застосовуються один раз до порожньої БД; seed закінчується `VACUUM (ANALYZE)`.
Історичний `src/app.ts` із in-memory даними використовується тільки в unit-тестах; поточний Nest HTTP API (HW-16/18) працює з PostgreSQL, а `/db-health` перевіряє з'єднання з БД.

## Files

HW-26 використовує приватний S3-бакет у SeaweedFS та локальний edge з SDK-доступом
до origin. AWS-акаунт не потрібен. SeaweedFS запускається з обома access credentials,
тому анонімний доступ заборонений ([офіційний Docker quick start](https://github.com/seaweedfs/seaweedfs#docker)).
Дані сховища — tmpfs 1 GiB; healthcheck чекає саме 403 від S3 endpoint.
Публічних ACL чи bucket policy немає. SeaweedFS обрано як доступний S3-сумісний
сервер: демо перевіряють справжню валідацію підпису, TTL і приватність бакета.

| Змінна | Призначення / типове локальне значення | Джерело |
| --- | --- | --- |
| STORAGE_ENDPOINT | `http://127.0.0.1:22650`; порожнє для AWS | Infisical dev/prod; export у Grading |
| STORAGE_PUBLIC_ENDPOINT | Необов'язковий endpoint для підпису; compose API використовує адресу, доступну браузеру | Infisical / compose |
| STORAGE_ACCESS_KEY | S3 access key; локально `hw26user` | Infisical dev/prod; export у Grading |
| STORAGE_SECRET_KEY | S3 secret key; локально `hw26secretpass` | Infisical dev/prod; export у Grading |
| STORAGE_BUCKET | `hw26-files` | Infisical dev/prod; export у Grading |
| STORAGE_REGION | `us-east-1` | Infisical / export; default у коді |
| STORAGE_PRESIGN_SECONDS | 120 секунд; дозволено 1–900 | Infisical; default у коді |
| EDGE_PORT | 22651 | Оточення; default у коді |
| DB_URL, DB_PASSWORD | Наявний PostgreSQL | Infisical; export у Grading |
| JWT_KID, JWT_PRIVATE_KEY, JWT_PUBLIC_KEY, REFRESH_TOKEN_PEPPER | Наявна авторизація HW-24 | Infisical; тимчасова генерація у Grading |
| SKIP_VAULT | 1 лише для грейдингу/CI | Оточення runner |

Нових env-файлів немає. Усі три `demo:*` явно проходять через
`bash scripts/with-secrets.sh dev …`. У звичайній роботі додайте STORAGE змінні
до того самого Infisical-проєкту HW-11. CDN signing key не потрібен: публічний
edge не видає CloudFront signed URL. Для приватного контенту майбутній
`GET /files/:id` має перевіряти гард і видавати короткий redirect або signed cookie;
ключ підпису тоді теж надходитиме з Infisical.

Контракт API (Bearer з `/auth/login`):

- `POST /uploads/intent`, заголовок `Idempotency-Key`, тіло
  `{"contentType":"image/png","size":123,"filename":"ignored.png"}`.
  Сервер повертає `id`, `key`, `url` або multipart `uploadId`, `partSize`, `parts`.
  filename ігнорується; розширення береться тільки з allowlist. Повтор того самого
  ключа повертає той самий запис, інше тіло — 422; паралельні наміри серіалізує
  PostgreSQL advisory lock. Статус у таблиці files — PENDING.
- Клієнт робить PUT напряму за URL; для single PUT передає оголошений розмір.
- `POST /uploads/resume`, тіло `{"id":"uuid"}`: пагінований ListParts,
  `existing` та свіжі URL лише на відсутні частини. Чужий id — 404.
- `POST /uploads/commit`, те саме тіло: multipart звіряє послідовність і розміри
  частин та виконує Complete; HeadObject звіряє розмір і Content-Type.
  Немає байтів чи частин — 409; тільки успіх переводить статус у COMPLETED.

120 секунд достатньо для аватарки з форми й обмежує час використання втраченого
URL. Відкликати presigned окремо не можна; STS credentials можуть скоротити строк.
У demo:upload звичайні URL, включно з put-offline і tampered, мають TTL 120 секунд.
Лише після цих перевірок API перезапускається на іншому порту з TTL 3 секунди:
він комітить попередній файл і видає окремий URL для expired. Демо перевіряє
обидва строки й повторює PUT коротким URL після очікування.
URL не пишуться в логи. Content-Type є заявою клієнта: magic-byte перевірка та
сканування залишаються наступним етапом. Presigned PUT може перезаписувати той
самий ключ до закінчення TTL; для суворої незмінності потрібне versioning із
фіксацією VersionId або копіювання перевіреної версії в окремий фінальний ключ.

Поріг multipart = `3 × 5 MiB = 15 MiB`: від трьох частин відновлення вже економить
щонайменше два повторні PUT. Розмір частини =
`max(5 MiB, ceil(size / 10000 / MiB) × MiB)`: не більше 10 000 частин, усі крім
останньої не менші за 5 MiB. Приймаємо максимум 5 TiB. Демо бере 15 MiB,
завершує перший процес кодом 17 після двох PUT, запускає новий процес без
S3 credentials, який сам викликає resume й доливає одну частину. ETag із `-3`
перевіряється як multipart-ознака, а не MD5 цілого файла.

`npm run build && npm run start:edge` запускає локальний CDN. Він читає тільки
`assets/` своїми S3 credentials, кешує відповіді з origin `public,max-age`, передає
origin Cache-Control і ставить X-Cache: MISS/HIT. Кеш у пам'яті обмежено 128
об'єктами. HEAD повертає ті самі заголовки й Content-Length, що GET, без тіла;
demo:cdn перевіряє це для порожнього та прогрітого кешу. Для великих production
assets потрібен дисковий/керований CDN кеш.
`publishAsset` завантажує `assets/app.<sha256>.css` та ставить на об'єкті
`public, max-age=31536000, immutable`. Нове тіло — новий URL, інвалідацій нуль;
старе ім'я залишається HIT зі старими байтами. Звичайні uploads через edge
не відкриваються. Демо створюють власний edge з порожнім кешем і унікальні keys,
видаляють об'єкти та abort-ять незавершені multipart у finally; жодних спільних
даних чи чужих upload-сесій не очищають.

AWS-форма: S3 Block Public Access увімкнено, CloudFront OAC підписує origin
requests (`SigningBehavior: always`, `SigningProtocol: sigv4`). Приклад bucket
policy; замініть account, distribution і bucket на свої:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "AllowOnlyOurCloudFrontOAC",
    "Effect": "Allow",
    "Principal": {"Service": "cloudfront.amazonaws.com"},
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::YOUR-BUCKET/assets/*",
    "Condition": {"StringEquals": {
      "AWS:SourceArn": "arn:aws:cloudfront::123456789012:distribution/YOUR-DISTRIBUTION"
    }}
  }]
}
```

Доступ на завантаження та Head/List/Complete надається окремій IAM ролі API;
edge у production потребує лише GetObject на assets. Локально використано dev
credentials емулятора. Lifecycle `AbortIncompleteMultipartUpload: 7 days` —
рекомендація для production-бакета; у цьому стенді правило не налаштоване,
`PutBucketLifecycleConfiguration` не викликається. Демо прибирають власні
незавершені завантаження через AbortMultipartUpload у finally. Для PENDING
старших за добу планується
BullMQ cleanup: AbortMultipartUpload → DeleteObject → видалення рядка; такої
production job у цьому ДЗ немає. Дампи HW-15 можна спрямувати в окремий backup
prefix з retention policy; Glacier змінює RTO, restore-drill залишається потрібним.

### Числа демо

Фактичний прогін 2026-10-29, SeaweedFS із digest у compose, чистий окремий
compose-проєкт `marketplace-hw26-check` (порти 25432/26432/22652), усі exit 0.
Multipart запущено двічі поспіль без ручного очищення, результати однакові.

```text
# demo:upload
intent=200
key-from-server=1
api-alive=0
put-offline=200
commit=200
commit-without-bytes=409
tampered=403
expired=403

# demo:multipart — обидва прогони
head-before-complete=404
resumed-parts=1
complete=200
size-match=1
etag-multipart=1

# demo:cdn
direct=403
edge-miss=200
edge-hit=200
cache-hit=1
new-name=1
new-url=200
content-changed=1
```

Додатково: `npx tsc --noEmit`, 46/46 наявних тестів (`npm test`), статична
перевірка обгорток та скан вмісту на приватні ключі/живі env URL — успішні.


## Kubernetes

ДЗ #28 розгортає той самий Nest Marketplace API, а не окремий health-only сервіс.
kind — один control-plane вузол, NodePort 30080 → host `127.0.0.1:22800`.
Підіймав на macOS ARM64 / Docker Desktop із 7,75 GiB RAM для Docker VM
(8 321 515 520 байтів за `docker info`). Окремого memory flag у kind немає:
вузол ділить бюджет Docker. Другого локального кластера не запускаємо.

| Змінна | Джерело | Призначення |
| --- | --- | --- |
| `DB_PASSWORD` | сховище Infisical (#11); export у Grading | Пароль PostgreSQL, обов'язковий для цього розгортання |
| `AUTH_SECRET` | сховище Infisical (#11); export у Grading | Наявний realtime HMAC ключ, ≥32 символи |
| `JWT_KID` | сховище Infisical (#11) | Ідентифікатор ES256 ключа |
| `JWT_PRIVATE_KEY` | сховище Infisical (#11) | PKCS8 PEM у base64 |
| `JWT_PUBLIC_KEY` | сховище Infisical (#11) | SPKI PEM у base64 |
| `REFRESH_TOKEN_PEPPER` | сховище Infisical (#11) | Наявний pepper refresh tokens |
| `PULUMI_CONFIG_PASSPHRASE` | сховище Infisical (#11); export у Grading | Шифрування локального state, не передається в Pod |
| `PULUMI_BACKEND_URL` | export; default `file://$PWD/.pulumi` | Тільки локальний файловий backend |
| `KIND_CLUSTER_NAME` | Оточення; default `hw28` | Ім'я кластера, context `kind-hw28` |
| `IMAGE` | Оточення; default `marketplace:hw28` | Тег для build/load/scan/Pulumi; fallback у infra/Pulumi.dev.yaml |
| `NPM_TOKEN_FILE` | Локальний тимчасовий файл; default `.npm_token` | BuildKit секрет, для public npm лише приманка |
| `SCAN_MAX` | CI / оточення; default 50 | Максимум виправних HIGH+CRITICAL знахідок |
| `LOAD_WORKERS` | Оточення; default 16 | Число паралельних клієнтів, 1–256 |
| `LOAD_INTERVAL_MS` | Оточення; default 0 | Пауза після кожної відповіді на кожному воркері, 0–60000 мс |
| `LOAD_MAX_SECONDS` | Оточення; default 300 | Бюджет дозбору 5000 запитів після rollout або вікна baseline, 1–3600 с |
| `LOAD_BASELINE_SECONDS` | Оточення; default 20 | Мінімальне вікно baseline без rollout, 1–300 с |
| `ROLLOUT_PROFILE` | Оточення; default `hardened` | Нормальний або навмисно зламаний вимір |

Pulumi першою дією перевіряє всі обов'язкові змінні й називає відсутні,
до створення provider або звернення до кластера. Namespace, Deployment API,
Deployment PostgreSQL, два Services, Secret, PDB та HPA створює тільки
`infra/index.ts`. `kubectl apply` не використовується. Secret `data` кодується
base64 і позначається `pulumi.secret`; Deployment має тільки envFrom/secretKeyRef.
Це відокремлює секрети від git, але base64 не є шифруванням etcd. У production
потрібні RBAC, encryption at rest і мінімальні права. ESO синхронізує секрети
із зовнішнього менеджера в K8s Secret; Secrets Store CSI Driver монтує їх у Pod.
Оператори в цьому локальному стенді не встановлюються.

Production Dockerfile окремий (`docker/Dockerfile`), щоб не зламати попередній
compose ops-образ із PostgreSQL CLI. Дві стадії: Debian Node builder і distroless
Node 22 runtime. USER/runAsUser — числовий 65532. npm-токен читається лише
через RUN --mount=type=secret; немає ARG із секретом, COPY секрету чи env-файлів.
Public npm токена не потребує, тому demo:image генерує випадкову приманку,
перезбирає образ і шукає її в history, config та байтах усіх docker save layers,
включно з нижніми шарами, де COPY + rm лишив би файл. Shell перевіряється
справжнім docker run --entrypoint sh; UID — process.getuid() у runtime.

Trivy формує JSON-звіт про виправні HIGH/CRITICAL знахідки. `scripts/scan.mjs`
підраховує `Results[].Vulnerabilities`, звіряє кількість зі SCAN_MAX та повертає
відповідний exit code; помилка сканера ніколи не стає gate=pass. Робочий поріг
50 використовується тим самим npm run scan у CI. Це бюджет, а не обіцянка
образу без CVE: звіт і gate можуть змінюватися разом із базою сканера.

`/healthz` перевіряє живий процес, `/readyz` — готовність і доступність PostgreSQL.
Перед listen є прогрів 4 с. На SIGTERM ready стає false, сокет ще 5 с приймає
трафік для поширення EndpointSlice/kube-proxy, потім app.close закриває сервер
і пул. terminationGracePeriodSeconds=20 > drain=5. RollingUpdate:
maxUnavailable=0, maxSurge=1, readiness period=1 с, minReadySeconds=2.
Ініціалізатор у кожному Pod застосовує міграції під PostgreSQL advisory lock;
PostgreSQL у стенді використовує emptyDir: це одноразова локальна БД,
не production persistence чи гарантія zero downtime під час зміни схеми БД.

StartupProbe дає процесу до 30×1=30 с на старт; до її успіху liveness/readiness
не викликаються. Після старту liveness має period=3 с та failureThreshold=3,
тобто приблизно 9 с постійної несправності до рестарту. Збільшений
initialDelaySeconds затримував би перевірку навіть швидкого старту;
startupProbe переходить до звичайного режиму одразу після першого успіху.

PDB minAvailable=1 при replicas=2 дозволяє одне добровільне виселення.
demo:pdb чекає currentHealthy=2 і disruptionsAllowed≥1, викликає справжній
policy/v1 Eviction API через локальний kubectl proxy та читає HTTP-коди.
Перший запит витрачає бюджет, другий виселяє інший початковий Pod і має 429.
Після виміру чекаємо новий здоровий Pod і відновлення бюджету; delete pod
для демонстрації не використовується, бо він обходить PDB.

HPA autoscaling/v2: minReplicas=2, maxReplicas=4, CPU utilization=70% і CPU
requests у контейнера. У kind немає metrics-server, тому CPU unknown та
відсутність масштабування очікувані. `spec.replicas=2` лишається для цього
локального кластера. У production з metrics-server Pulumi та HPA конфліктували б
за це поле; тоді replicas потрібно виключити з керування Pulumi (ignoreChanges
і узгоджений життєвий цикл state), а масштабування віддати HPA.

Rollout: числовий profile=1 означає hardened, profile=0 — broken. Генератор
з налаштовуваною кількістю клієнтів пише кожен HTTP-код у власний tempfile, transport
errors — 000. Запити не повторюються приховано; requests/ok/failed читаються
з цього файла, після ≥5000 запитів і завершення rollout. Міряється зміна REV
у pod template через Pulumi, не kubectl patch. Зламаний профіль прибирає проби,
дозволяє maxUnavailable=1 та закриває сокет без дренажу; після виміру hardened
відновлюється. Генератор і тимчасовий файл прибираються у finally. Навантаження налаштовується
через LOAD_WORKERS і LOAD_INTERVAL_MS; вивід містить їхні фактичні значення.
Пауза не є глобальним RPS-лімітом: кожен воркер чекає її після завершення запиту.
Для повільного темпу бюджет очікування LOAD_MAX_SECONDS збільшено до 300 с;
мінімум 5000 запитів та вимога failed=0 зберігаються.

`demo:baseline` використовує той самий генератор, URL, темп, таймаут 2 с та
підрахунок кодів, але тільки читає стан hardened Deployment: не виконує Pulumi up
і не змінює ревізію. Він працює щонайменше LOAD_BASELINE_SECONDS і до 5000 запитів.
Baseline теж завершується помилкою при failed>0. Порівнюйте його з rollout
на тих самих налаштуваннях; помилки фону означають шум середовища, а не доказ
проблеми дренажу. Ні HTTP-помилки, ні 000 не відкидаються, повторних спроб немає.
Історичні числа нижче отримано з 16 воркерами без паузи.

### Власні виміри HW-28

Фактичні прогони 2026-11-09, kind 0.33.0 / Kubernetes 1.35.0, Docker VM
7,75 GiB; kind control-plane разом із сервісами споживав близько 1,066 GiB.
Кластер був готовий за 18 с після завантаження node image. Pulumi up двічі:
спершу 10 ресурсів створено, потім 10 unchanged.

```text
# demo:image
stages=2
shell-inside=0
runtime-uid=65532
token-in-history=0
token-in-config=0
token-in-layers=0

# demo:rollout, hardened
profile=1
requests=70701
ok=70701
failed=0
rollout-seconds=21.898

# demo:rollout, hardened — повторний прогін
profile=1
requests=62028
ok=62028
failed=0
rollout-seconds=18.882

# demo:rollout, broken (після виміру hardened відновлено)
profile=0
requests=19312
ok=12775
failed=6537
rollout-seconds=6.943

# demo:pdb
healthy=2
minAvailable=1
evict-1=201
evict-2=429
```

Trivy: found=28, max-allowed=-1 → gate=fail / exit 1;
max-allowed=99999 → gate=pass / exit 0. Кількість CVE залежить від дати бази.
Усі 7 обов'язкових змінних перевірено окремими env -u: preview exit 1 і назва
відсутньої змінної в повідомленні. З фактичного кластера перевірено різні проби,
maxUnavailable=0, grace>drain, HPA v2 2..4, PDB budget=1 після відновлення та
нуль значень runtime Secret у Deployment. 46/46 попередніх API тестів пройшли.

Повторна перевірка 2026-11-12 з `LOAD_WORKERS=1 LOAD_INTERVAL_MS=5`:
baseline — requests=5008, ok=5008, failed=0, baseline-seconds=43.363;
rollout — requests=5007, ok=5007, failed=0, rollout-seconds=17.884.
Generation Deployment до й після baseline однакова. 50/50 тестів пройшли,
зокрема перевірки 1/2 воркерів, паузи, збереження 503/000 і відмови на
некоректних env. Ці результати стосуються цього прогону; помилки на іншій машині
слід звіряти з її baseline за тих самих параметрів, а не віднімати з failed.


## Observability

Pino пише JSON у stdout. `trace_id` береться з `trace.getActiveSpan()` у mixin;
власний UUID для кореляції не генерується. AsyncLocalStorage зберігає `tenant`,
`idempotencyKey`, а після успішного AuthGuard — перевірений `userId` з HW-24.
Ініціалізація OTel — перший імпорт main.ts; ручні серверні та вкладені спани
використовують W3C propagation й OTel AsyncLocalStorage context manager.
Сервер продовжує вхідний traceparent; 5xx → ERROR, 4xx → Unset.
Шлях картки товару: products.controller → products.service → products.repo.
Оформлення замовлення також логоване в трьох шарах без передачі req заради логів.

| Змінна | Джерело | Призначення |
| --- | --- | --- |
| OTEL_EXPORTER_OTLP_ENDPOINT | Infisical dev/prod (#11); export у Grading | Базовий OTLP HTTP URL; експортер додає /v1/traces |
| OTEL_SERVICE_NAME | Infisical / export | Ім'я сервісу OTel |
| PROMETHEUS_URL | Infisical / export | API Prometheus для перевірки скрейпінгу |
| TRACE_API_URL | Infisical / export | Jaeger Query API; demo:trace додатково чекає експортований трейс |
| GRAFANA_ADMIN_USER | Infisical / export | Адміністратор локального Grafana |
| GRAFANA_ADMIN_PASSWORD | Infisical / export | Пароль Grafana, Compose вимагає явного значення |
| OBS_DB_URL | Infisical / export у Grading | Ізольований PostgreSQL демо, не production DB |
| OBS_PORT | export, лише для локального стенда | 22910 для постійного API; демо вибирають вільний порт |
| SKIP_VAULT | grader/CI export | Уже наявний аварійний вхід обгортки |

Нових env-файлів немає. Усі три npm demo-скрипти містять
`scripts/with-secrets.sh` безпосередньо; адреси й креденшели для звичайного
запуску додаються в наявний Infisical. Доступ до live Infisical не перевірявся.
Локальні credentials PostgreSQL у compose є лише фікстурою одноразового стенда.

Не логуємо тіла запитів, query strings, cookies і сирі URL. Redaction явно
покриває `headers.authorization`, `req.headers.authorization`, `req.body`, `body`,
`password`, `token`, `refresh_token`, `credentials.password`, `user.password`.
Довільний вкладений об'єкт автоматично не захищається: його не слід передавати
логеру без окремого контракту та redact path. Auth request має рядок `event=request`,
але body й bearer token до нього не потрапляють.

RED рахується один раз на finish/close, включно з помилками. Лейбли:
method (обмежений набір), route (`req.route.path`, для невідомих — `unmatched`),
status (HTTP-код). ID, tenant, userId і trace_id у метрики не потрапляють.

| Панель / питання RED | PromQL |
| --- | --- |
| Rate: скільки запитів/с за маршрутом? | `sum by (method, route) (rate(http_requests_total[1m]))` |
| Errors: яка частка запитів повертає 5xx? | `sum(rate(http_requests_total{status=~"5.."}[1m])) / clamp_min(sum(rate(http_requests_total[1m])), 0.000001)` |
| Duration: який p95 за маршрутом? | `histogram_quantile(0.95, sum by (le, route) (rate(http_request_duration_seconds_bucket[1m])))` |

Файл: `observability/grafana/dashboards/red.json`. Обидва datasources і dashboard
provisioning лежать поряд у репозиторії. Вікно rate — 1 хвилина, scrape — 5 с.
Бакети у секундах: **0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1, 2.5, 5,
10, 30, 60, 120**, далі автоматичний +Inf. Демо містить справжній `pg_sleep(1.2)`;
120 с дає запас понад цей найгірший контрольований випадок. Це не обіцянка
обмеження будь-якого production-запиту: поза діапазоном потрібні нові бакети.
`above-top-bucket` обчислюється як count мінус bucket з останньою межею
масиву `buckets` із `src/observability/http.ts` (зараз 120 с). Сервер передає
ці межі демо через IPC, тому додавання бакета не потребує зміни перевірки.

Кожне демо стартує новий процес, реєстр метрик і exporter, створює власну SQL-схему
та видаляє її при завершенні. demo:logs перевіряє одиночний запит, burst із 8
паралельних запитів із різними traceparent та auth-запит із двома маркерами.
`burst-uneven` — max мінус min розмірів груп; повнота шарів кожної групи
перевіряється окремо. Auth-запит має пройти справжнє хешування/перевірку пароля,
SQL-транзакцію й видачу access/refresh токенів із HTTP 200.
demo:metrics прогріває success/error series, порівнює два HTTP-скрейпи /metrics,
робить 60 запитів (50 успішних, 10 з 500), включаючи повільний, потім 100 різних
ID; нових series не має бути. demo:trace провокує PostgreSQL division-by-zero,
робить forceFlush, звіряє реальні span IDs, батьків, вхідний traceparent і JSON-логи;
коли TRACE_API_URL заданий, перевіряє також появу трейса в Jaeger.
Значення не підставляються за очікуваннями: провал будь-якого assert дає exit 1.

### Власні виміри HW-29

Фактична перевірка 2026-11-12, Node 22.14.0, Docker Desktop ARM64,
7.75 GiB RAM для Docker VM. Усі три демо пройшли **тричі поспіль**, exit 0,
з однаковими числами; trace перевірявся також через Jaeger API.

| Демо | Прогін 1 | Прогін 2 | Прогін 3 |
| --- | --- | --- | --- |
| logs | layers=4, burst=8, burst-trace-ids=8, burst-uneven=0 | так само | так само |
| metrics | sent-ok=50, sent-fail=10, counter-delta=60, errors-delta=10, series=2→2, above-top-bucket=0 | так само | так само |
| trace | spans=2, orphan-spans=0, trace-matches-header=1, trace-matches-log=1, span-status-error=1 | так само | так само |

У logs усі три прогони також дали non-json-lines=0, distinct-trace-ids=1,
trace-id-matches-header=1, secret-req-logged=1, secret-in-logs=0.
`npm ci`, `npx tsc --noEmit` та 50/50 наявних тестів — успішні.

`docker stats --no-stream`: до запуску — жодного працюючого контейнера;
після старту PostgreSQL 58.90 MiB, Prometheus 21.71 MiB, Jaeger 11.03 MiB,
Grafana 78.99 MiB, разом **170.63 MiB**. Після демо та HTTP-трафіку:
63.44 + 25.49 + 20.42 + 78.97 = **188.32 MiB**.
Кластер HW-28 під час цього виміру вимкнений, спільне споживання не виміряне.
Для планування: його попередній вимір ~1.066 GiB плюс цей стенд ~0.184 GiB
дають ~1.25 GiB, нижче 7.75 GiB бюджету VM; це оцінка, а не спільний замір.
Перед здачею з активним кластером повторіть `docker stats --no-stream`.

API Grafana підтвердив три provisioned панелі; Prometheus бачить target
`marketplace` на 22910. Для rate/quantile потрібні щонайменше два скрейпи
та запити між ними: без приросту гістограми p95 закономірно NaN.

Повторна перевірка 2026-11-24 після уточнення демо: усі три сценарії пройшли
тричі поспіль із тими самими контрактними числами, 50/50 тестів — успішні.
Auth-перевірка тепер вимагає HTTP 200 і видачу access/refresh токенів справжнім
AuthController/AuthService; обидва маркери відсутні в логах. Додатковий прогін
із тимчасовою заміною останнього бакета 120 → 300 с також дав
`above-top-bucket=0`; після перевірки вихідний масив відновлено.


## AWS

смуга: запасна (LocalStack)

HW-31 виконується виключно локально, без AWS-акаунта та платних ресурсів.
Програми: `marketplace/infra/base/`, `marketplace/infra/demo/`; докази:
`marketplace/evidence/hw31/`. Регіон: `eu-central-1`.

teardown-run: https://github.com/nickzahornyi/node-pro-course/actions/runs/46258218561

Повторення (Node.js 22+, Docker, Pulumi 3.274.1):

```bash
cd marketplace # з кореня репозиторію
npm ci --prefix infra/base
npm ci --prefix infra/demo
npm run check --prefix infra/base
npm run check --prefix infra/demo
SKIP_VAULT=1 npm run hw31:verify
SKIP_VAULT=1 npm run hw31:stop
```

`SKIP_VAULT=1` — наявний у курсі режим локального грейдера: тут немає реальних
секретів, тільки публічні тестові ключі LocalStack. Усі npm-команди проходять через
`scripts/with-secrets.sh`; без цього прапорця працює звичайний Infisical-потік #11.
Нові env-файли не потрібні. `hw31:verify` створює base, зберігає фактичні дані API,
виконує IAM-експеримент, preview та невдалий demo up і зносить обидва стеки навіть
після помилки. `hw31:stop` прибирає лише контейнер і мережу цього ДЗ.

Окремі команди: `up:base`, `up:demo`, `destroy:demo`, `destroy:base`,
`demo:failover`, `demo:nat`, `demo:alb`, `hw31:evidence`, `hw31:iam`.
Демо чесно друкують `not-evaluated-localstack`: локальна емуляція не є виміром
AWS failover, здоров'я справжнього ALB чи оплаченої години NAT.
`up:demo` повинен завершитися помилкою недоступного сервісу, не успіхом.

Образ — `localstack/localstack:4.14.0`, порт — `127.0.0.1:23166`, без auth token.
Ціна піна: «pinning to a prior version will opt you out of any future updates or
security patches». Контейнер не має Docker socket, production credentials чи
постійних даних; після destroy його можна видалити. Не видаляйте контейнер перед
`destroy`: стан Pulumi і стан емулятора мають залишатися узгодженими.

`aws:defaultTags` і регіон задані в обох `Pulumi.<stack>.yaml`. Провайдер явно
спрямовує всі використані API на LocalStack і використовує `test/test`; він не
бере credentials із AWS-профілю. Навіть `pulumi preview` може виконувати provider
API calls або data-source reads — тут вони спрямовані на LocalStack.
Див. [конфігурацію Pulumi для LocalStack](https://docs.localstack.cloud/aws/connecting/infrastructure-as-code/pulumi/).

Бюджет описаний першим у base: COST/MONTHLY/$5, ACTUAL/GREATER_THAN/20/PERCENTAGE.
Мережа залежить від нього, коли його створення ввімкнене. У Community Budgets API
недоступний: локальний wrapper явно виставляє `HW31_SKIP_BUDGET=1`; бюджет
перевіряється за кодом, а не видається за створений ресурс. Адреса повідомлень
`hw31@example.invalid` — локальний placeholder, листів немає.

LocalStack цю IAM-політику не застосовує. Я не перевіряв її виконання локально,
бо підтвердити AWS IAM enforcement локально неможливо. `evidence/hw31/iam.json`
містить trust і permissions із API. `localstack-iam.txt` — власний експеримент:
explicit Deny не зупиняє запис у S3, фіктивний ключ читає той самий об'єкт,
`ENFORCE_IAM=1` не забезпечує захисту. Рядки логу про заборону рахуються окремо
від звичайних запитів IAM; сирий лог збережено поруч. Тестовий бакет, об'єкт,
користувач і ключ видаляються після експерименту. `iam.txt` не містить вигаданих
`sim-allowed`/`sim-denied`.

OIDC trust обмежений `aud=sts.amazonaws.com` та двома шаблонами
`repo:nickzahornyi/node-pro-course:*` і `repo:nickzahornyi@*/node-pro-course@*:*`.
Policy містить тільки названі actions, без wildcard в Action. ARN з account
`000000000000` належать емулятору; це не готова роль для AWS-акаунта.
Destroy-права стосуються demo; base, включно з IAM-роллю, зносить локальний оператор.
Наведені права — предмет code review, а не доведена на AWS політика.

| Дозвіл | Призначення |
| --- | --- |
| `ec2:DescribeVpcs` | Перевірка VPC |
| `ec2:DescribeSubnets` | Кількість підмереж і AZ |
| `ec2:DescribeRouteTables` | Відсутність default route у приватних підмережах |
| `ec2:DescribeSecurityGroups` | Перевірка SG |
| `ec2:DescribeNatGateways` | Інвентар NAT |
| `ec2:DescribeAddresses` | Інвентар EIP |
| `rds:DescribeDBInstances` | Читання стану RDS |
| `rds:DescribeDBSubnetGroups` | Читання DB subnet group |
| `rds:ListTagsForResource` | Читання тегів RDS |
| `rds:DeleteDBInstance` | Знесення demo DB |
| `rds:DeleteDBSubnetGroup` | Знесення subnet group після DB |
| `elasticloadbalancing:DescribeLoadBalancers` | Інвентар ALB |
| `elasticloadbalancing:DescribeTargetGroups` | Читання target group |
| `elasticloadbalancing:DescribeTargetHealth` | Стан Lambda target |
| `elasticloadbalancing:DescribeListeners` | Читання HTTP listener |
| `elasticloadbalancing:DescribeTags` | Читання тегів ELB |
| `elasticloadbalancing:DescribeLoadBalancerAttributes` | Читання атрибутів ALB |
| `elasticloadbalancing:DescribeTargetGroupAttributes` | Читання атрибутів TG |
| `elasticloadbalancing:DeleteLoadBalancer` | Знесення ALB |
| `elasticloadbalancing:DeleteTargetGroup` | Знесення TG |
| `elasticloadbalancing:DeleteListener` | Знесення listener |
| `elasticloadbalancing:DeregisterTargets` | Від'єднання Lambda |
| `lambda:GetFunction` | Читання demo function |
| `lambda:GetPolicy` | Читання дозволу ALB |
| `lambda:ListTags` | Читання тегів Lambda |
| `lambda:RemovePermission` | Видалення дозволу ALB |
| `lambda:DeleteFunction` | Знесення Lambda |
| `iam:GetRole` | Читання execution role Lambda |
| `iam:ListRolePolicies` | Перевірка inline policies execution role |
| `iam:ListAttachedRolePolicies` | Перевірка attached policies execution role |
| `iam:ListInstanceProfilesForRole` | Перевірка зв'язків перед видаленням ролі |
| `iam:DeleteRole` | Видалення тільки execution role Lambda |
| `ec2:DeleteNatGateway` | Знесення NAT із тегами Project/Stack=demo |
| `ec2:ReleaseAddress` | Звільнення EIP із тегами Project/Stack=demo |
| `tag:GetResources` | Пошук ресурсів за Project |

`Resource: "*"` для інвентаризації потрібний для list/describe API. Права видалення
RDS, ELB, Lambda та її execution role обмежені ARN; EC2 — тегами demo.

**RDS Multi-AZ проти мого стека #15.** У репозиторії #15 — Compose PostgreSQL,
PgBouncer та `scripts/backup.sh`/restore drill. RDS instance Multi-AZ бере на себе
standby в іншій AZ, реплікацію, кероване перемикання, автоматичні backups і
обслуговування DB instance. Standby не є read replica для масштабування читань.
PgBouncer/керування пулом з'єднань, міграції, індекси, retry/reconnect застосунку,
перевірка відновлення, політика retention та логічні експортні копії залишаються
нашою відповідальністю. Lambda у цьому ДЗ — окремий health-response target,
не розгорнутий marketplace API і не доказ доступу до RDS.

KMS — шар шифрування під сховищем #11: може захищати `ENCRYPTION_KEY`, але не
замінює доставку й ротацію секретів через Infisical. Customer-managed key тут
не створюється; у визначенні RDS увімкнене storage encryption без власного ключа.

Backend, як у #28, локальний `file://`, але окремий `.pulumi/hw31-state`.
Окремий `PULUMI_HOME=.pulumi/hw31-home` не змінює глобальний Pulumi login.
На локальній смузі такий backend дозволений. GitHub runner не бачить ноутбук:
workflow відтворює власний тимчасовий стенд, зносить його й завантажує evidence.
Це не віддалене знесення ноутбука. Реальний AWS варіант потребував би спільного
backend та перевіреного OIDC, тут workflow навмисно не автентифікується в AWS.
`schedule` і `workflow_dispatch` присутні. Локальний контракт — виміряне
`state-resources-left=0` для **обох** стеків; недоступні RDS/ALB API не підміняються
вигаданими нулями. Посилання вище веде на успішний прогін цього workflow в GitHub Actions.

**Вартість.** Фактичні AWS-витрати цього варіанта — $0: ресурси існують лише в
Docker. Нижче навчальний розрахунок за ставками з умови (знімок 24.08.2026),
а не підтверджений актуальний комерційний кошторис. Місяць = 730 годин.

| Позиція | $/год (еквівалент) | $/730 год |
| --- | ---: | ---: |
| ALB | 0.027 | 19.71 |
| RDS db.t4g.micro Multi-AZ | 0.037 | 27.01 |
| gp3 20 GiB Multi-AZ | 5.48 / 730 | 5.48 |
| 2 public IPv4 ALB | 0.010 | 7.30 |
| LCU, припущення навчального навантаження | 0.29 / 730 | 0.29 |
| Разом без NAT | 0.081904 | 59.79 |
| Опційний NAT + одна IPv4 | 0.057 | 41.61 |

4 години за середньою ставкою ≈ $0.328; доба ≈ $1.966. Це модель, не рахунок:
округлення сервісів і Lambda requests/duration залежать від використання.
Офіційні сторінки переглянуто 24.11.2026; дату публікації поточного прайса вони
не вказують: [ALB](https://aws.amazon.com/elasticloadbalancing/pricing/),
[RDS PostgreSQL](https://aws.amazon.com/rds/postgresql/pricing/),
[VPC/NAT/IPv4](https://aws.amazon.com/vpc/pricing/).
ALB/NAT округлюють частину години до повної; RDS — посекундно з мінімумом 10 хв
після billable status change. У локальному ДЗ оплаченої NAT-години немає.

Фактичний образ 4.14.0 повертає формулювання `not included in your current license
plan or has not yet been emulated by LocalStack`. Перевірка приймає і це
формулювання, і `not included within your LocalStack license` з умови. Сирий
`501.txt` не редагується під grep грейдера; точна фраза залежить від емулятора.

Перевірено локально 24.11.2026: обидва `tsc --noEmit` успішні; 2 публічні +
2 приватні підмережі у 2 AZ, 0 default routes у приватних таблицях, 3 SG,
12 тегованих ресурсів. IAM-експеримент підтвердив `deny-all=200`, `fake-key=200`,
`enforce-iam-log-lines=0`. Preview містить RDS Instance, ALB і target group;
реальний demo up повернув HTTP 501. Після `pulumi destroy` обох стеків:
`state-resources-left=0`. Це докази локального прогону, не тест реального AWS.
