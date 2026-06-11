Название принято — **Sharua** (каз. *шаруа* — «дело, работа, хозяйство»). Сильный локальный нейминг: разговорное, понятное казахоязычной аудитории, не звучит как калька с английского. Это плюс для регионов, где как раз и сидит ваша целевая бригада. Запомните это — к нему вернёмся в анализе рисков.

Я отвечу как **CTO и co-founder маркетплейс-стартапа с 10+ годами на рынке Казахстана и СНГ, лауреат Digital Bridge Founders Award и ментор Astana Hub** — человек, который лично хоронил два двусторонних маркетплейса на leakage-проблеме и поднял один.

Сразу главный CTO-вердикт, без подсластителей (и здесь я опираюсь на то, что вы — стратег экосистемы Halyk и каждый день думаете про Kaspi/Freedom и marketplace-ликвидность): **архитектурно ТЗ написано грамотно, но продуктовая модель MVP содержит встроенную бомбу — "match → WhatsApp".** Вы спроектировали платформу, которая своими руками выгоняет транзакцию наружу до того, как успела её монетизировать. Это не деталь, это центральный изъян. Я спроектирую всё, что просили, но в разделах 10 и финальном анализе я разберу, почему текущая монетизация почти не работает, и что чинить. Поехали по 15 разделам.

---

## 1. Product Vision

**Проблема.** В Казахстане рынок строительных и ремонтных работ (частные дома, ИЖС, ремонт квартир, отделка, мелкие подряды) живёт в «серой» зоне: поиск идёт через WhatsApp-группы, Telegram-каналы, OLX, Krisha (косвенно) и сарафанное радио. Боли двусторонние:

- **Заказчик** не может оценить надёжность бригады (нет истории, нет репутации, нет верификации), тратит дни на обзвон, нарывается на срыв сроков и «кидков».
- **Строитель/бригада** в межсезонье простаивает, не имеет стабильного потока лидов, зависит от «своих» прорабов и теряет деньги на простоях.

Рынок огромный и фрагментированный: тысячи микро-бригад (2–8 человек), почти нулевая цифровизация предложения, при этом высокая цифровизация спроса (Каждый казахстанец сидит в Kaspi/WhatsApp).

**Решение.** Sharua — мобильный маркетплейс-«доска» (lead-generation marketplace), соединяющий заказчиков и бригады по городу + специализации + рейтингу. MVP сознательно не лезет в сделку: это discovery-слой, который доводит до взаимного согласия и передаёт контакт.

**Ценность.**
- Заказчику: быстрый подбор бригад с профилем, специализацией, (в будущем) рейтингом — вместо хаоса в чатах.
- Строителю: входящий поток заказов по своему профилю и городу + витрина, которую можно «поднять» за деньги.

**Целевая аудитория (Казахстан, 2026).**
- *Спрос:* частники 25–55 лет, ИЖС в Алматы/Астане/Шымкенте/областных центрах, ремонт квартир, дачи.
- *Предложение:* бригадиры 28–50 лет, преимущественно казахоязычные, низкая цифровая грамотность, телефон = WhatsApp.

**Ключевой сценарий (jobs-to-be-done).** «Мне надо залить фундамент / сделать ремонт под ключ — найти проверенную бригаду в моём городе за час, а не за неделю обзвонов».

---

## 2. Functional Requirements (по ролям)

**Guest (неавторизованный)**
- Просмотр лендинга/витрины бригад и заказов (read-only, с лимитами)
- Регистрация по номеру телефона (OTP)
- Авторизация
- Просмотр публичных профилей бригад без контактов

**Customer (Заказчик)**
- Создать/редактировать профиль заказчика
- Создать/редактировать/закрыть заказ (Job)
- Поиск и фильтрация бригад
- Просмотр профиля бригады
- Отправить «интерес» (Invitation) бригаде
- Получать отклики (Application) от бригад на свой заказ
- Принять/отклонить отклик → Match
- После Match: получить контакт/кнопку перехода в WhatsApp
- Купить VIP Job (продвижение заказа)
- Пожаловаться на бригаду

**Builder (Строитель/Бригадир)**
- Создать/редактировать профиль строителя
- Создать/редактировать профиль бригады (Brigade), указать специализации, размер, город, фото работ
- Поиск и фильтрация заказов
- Откликнуться на заказ (Application)
- Получать приглашения (Invitation) от заказчиков
- Принять/отклонить приглашение → Match
- После Match: переход в WhatsApp
- Купить Premium Builder (поднятие профиля)
- Пожаловаться на заказчика

**Admin**
- Управление пользователями (поиск, блок/разблок, бан по телефону/устройству)
- Модерация заказов и профилей бригад (пре-/пост-модерация)
- Обработка жалоб (review queue)
- Управление специализациями (справочник)
- Управление премиум-подписками и оплатами (ручная коррекция)
- Управление рекламой
- Дашборд статистики (DAU/MAU, заказы, матчи, конверсия, выручка)

---

## 3. User Flows (пошагово)

**3.1 Регистрация**
1. Ввод номера телефона (формат +7) → 2. Отправка OTP (SMS-провайдер: Mobizon/SMSC.kz/Twilio) → 3. Ввод кода (TTL 5 мин, лимит попыток) → 4. Создание `User` (phone verified) → 5. Выдача JWT access (15 мин) + refresh (30 дней) → 6. Экран выбора роли.

**3.2 Авторизация**
1. Ввод телефона → OTP → верификация → выдача токенов. (Пароля нет — phone-first, как у Kaspi/InDrive. Это правильный выбор для вашей аудитории.)

**3.3 Создание профиля**
- Заказчик: имя, город, аватар (опц.) → `CustomerProfile`.
- Строитель: имя, город, опыт, фото → `BuilderProfile`; затем создаёт `Brigade` (название, размер, специализации[], мин. цена, портфолио-фото в S3/MinIO).

**3.4 Создание заказа (Customer)**
1. Тип работ (специализация) → 2. Город/район → 3. Описание + бюджет (вилка) → 4. Фото объекта (S3) → 5. Статус `active` → пре-модерация (авто+ручная) → публикация в ленте.

**3.5 Отклик на заказ (Builder)**
1. Builder находит Job в ленте/поиске → 2. Жмёт «Откликнуться» → 3. Создаётся `Application(job_id, brigade_id, status=pending)` → 4. Уведомление заказчику.

**3.6 Приглашение бригады (Customer)**
1. Customer открывает профиль бригады → 2. «Пригласить» (выбирает свой активный Job) → 3. `Invitation(job_id, brigade_id, status=pending)` → 4. Уведомление бригаде.

**3.7 Матчинг**
- Match возникает при **взаимном согласии**: либо `Application` принят заказчиком, либо `Invitation` принято бригадой. Создаётся `Match(job_id, brigade_id, customer_id, status=matched)`. До этого момента контакты скрыты.

**3.8 Переход в WhatsApp**
- После `Match` обеим сторонам открывается номер контрагента + deep-link `https://wa.me/<phone>?text=<prefilled>`. Платформа логирует событие `match_to_whatsapp` (критично для аналитики leakage).

**3.9 Покупка Premium Builder**
1. Builder → экран Premium → выбор плана (7/30 дней) → 2. Оплата (Kaspi Pay / карта через эквайер) → 3. Webhook подтверждает → `PremiumSubscription(active)` → 4. Флаг `is_premium` поднимает профиль в поиске/ленте.

**3.10 Покупка VIP Job**
1. Customer на своём заказе → «Продвинуть» → выбор срока → оплата → webhook → `Job.is_vip=true, vip_until=...` → подъём в ленте строителей.

---

## 4. Domain Design

Опишу сущности (назначение / ключевые поля / связи).

**User** — корневой аккаунт. `id, phone(unique), is_phone_verified, status(active/blocked), created_at`. Связи: 1—1 BuilderProfile, 1—1 CustomerProfile, 1—N UserRole, 1—N Device.

**UserRole** — какие роли активны у юзера. `id, user_id, role(enum: customer/builder/admin)`. Один аккаунт = обе роли (отдельные строки).

**BuilderProfile** — личность строителя. `id, user_id(unique), full_name, city_id, experience_years, avatar_url, rating_avg, rating_count, created_at`. Связи: 1—N Brigade.

**CustomerProfile** — заказчик. `id, user_id(unique), full_name, city_id, avatar_url, rating_avg, rating_count`.

**Brigade** — бригада (товар на витрине). `id, builder_id, name, size, description, min_price, city_id, is_premium, premium_until, portfolio[], rating_avg, status(active/hidden/banned)`. Связи: N—N Specialization (через BrigadeSpecialization), 1—N Application.

**Specialization** — справочник видов работ (фундамент, кровля, отделка, электрика, сантехника, ремонт под ключ…). `id, name_kz, name_ru, slug`.

**BrigadeSpecialization** — связь many-to-many. `brigade_id, specialization_id`.

**Job** — заказ. `id, customer_id, title, description, specialization_id, city_id, district, budget_min, budget_max, photos[], status(active/closed/expired/blocked), is_vip, vip_until, created_at`. Связи: 1—N Application, 1—N Invitation, 1—N Match.

**Application** — отклик бригады на заказ. `id, job_id, brigade_id, message, status(pending/accepted/rejected), created_at`. Unique(job_id, brigade_id) — нельзя откликнуться дважды.

**Invitation** — приглашение заказчиком бригады. `id, job_id, brigade_id, status(pending/accepted/rejected/expired), created_at`. Unique(job_id, brigade_id).

**Match** — факт взаимного согласия. `id, job_id, brigade_id, customer_id, source(application/invitation), status(matched/whatsapp_opened/cancelled), created_at`.

**Review** (V2, но сущность закладываем) — отзыв после Match. `id, match_id, author_id, target_type, target_id, rating(1-5), text, created_at`.

**PremiumSubscription** — премиум строителя. `id, builder_id, plan, price, status(active/expired), started_at, expires_at, payment_id`.

**Payment** — платёж. `id, user_id, type(premium/vip_job/ads), amount, currency(KZT), provider, provider_ref, status(pending/paid/failed/refunded), created_at`.

**Advertisement** — рекламный слот. `id, advertiser_name, image_url, target_url, placement(feed/search), priority, starts_at, ends_at, status`.

**Notification** — уведомления. `id, user_id, type, payload(jsonb), is_read, created_at`. Доставка: push (FCM) + in-app.

**Complaint** — жалоба. `id, reporter_id, target_type, target_id, reason, status(open/resolved/rejected), created_at`.

**City** — справочник городов РК. `id, name_kz, name_ru, region`.

**Device** — для анти-фрод/push. `id, user_id, fcm_token, device_hash, last_seen`.

**OtpRequest** — `id, phone, code_hash, attempts, expires_at, created_at` (или в Redis — см. ниже).

---

## 5. Database Design (PostgreSQL)

Ключевые принципы: `uuid` PK (gen_random_uuid), `timestamptz`, FK с `ON DELETE`-политикой, частичные и составные индексы под паттерны поиска.

**users**
- `id uuid PK`, `phone varchar(20) UNIQUE NOT NULL`, `is_phone_verified bool DEFAULT false`, `status varchar(16) DEFAULT 'active'`, `created_at timestamptz`
- Индексы: `UNIQUE(phone)`, `INDEX(status)`

**user_roles** — `id uuid PK`, `user_id uuid FK→users ON DELETE CASCADE`, `role varchar(16)`; `UNIQUE(user_id, role)`

**builder_profiles** — `id uuid PK`, `user_id uuid UNIQUE FK`, `full_name`, `city_id int FK→cities`, `experience_years int`, `avatar_url text`, `rating_avg numeric(2,1) DEFAULT 0`, `rating_count int DEFAULT 0`; INDEX(city_id)

**customer_profiles** — аналогично builder.

**cities** — `id serial PK`, `name_kz`, `name_ru`, `region`; INDEX(region)

**specializations** — `id serial PK`, `name_kz`, `name_ru`, `slug UNIQUE`

**brigades**
- `id uuid PK`, `builder_id uuid FK→builder_profiles ON DELETE CASCADE`, `name`, `size int`, `description text`, `min_price numeric(12,2)`, `city_id int FK`, `is_premium bool DEFAULT false`, `premium_until timestamptz`, `rating_avg numeric(2,1)`, `status varchar(16) DEFAULT 'active'`, `created_at`
- Индексы: `INDEX(city_id, status)`, `INDEX(is_premium, premium_until)`, `INDEX(rating_avg DESC)`, частичный `INDEX(status) WHERE status='active'`

**brigade_specializations** — `brigade_id uuid FK`, `specialization_id int FK`; `PK(brigade_id, specialization_id)`; INDEX(specialization_id) — критично для поиска бригад по виду работ.

**brigade_portfolio** — `id uuid PK`, `brigade_id FK`, `image_url`, `sort_order`

**jobs**
- `id uuid PK`, `customer_id uuid FK→customer_profiles`, `title`, `description text`, `specialization_id int FK`, `city_id int FK`, `district varchar`, `budget_min numeric(12,2)`, `budget_max numeric(12,2)`, `status varchar(16) DEFAULT 'active'`, `is_vip bool DEFAULT false`, `vip_until timestamptz`, `created_at`
- Индексы: составной `INDEX(city_id, specialization_id, status)` — главный для ленты строителя; `INDEX(is_vip, vip_until)`; `INDEX(created_at DESC)`; частичный `WHERE status='active'`. Для текстового поиска — `GIN (to_tsvector('simple', title||' '||description))`.

**job_photos** — `id, job_id FK, image_url, sort_order`

**applications** — `id uuid PK`, `job_id FK`, `brigade_id FK`, `message text`, `status varchar(16) DEFAULT 'pending'`, `created_at`; `UNIQUE(job_id, brigade_id)`; INDEX(brigade_id, status), INDEX(job_id, status)

**invitations** — структура симметрична applications; `UNIQUE(job_id, brigade_id)`

**matches** — `id uuid PK`, `job_id FK`, `brigade_id FK`, `customer_id FK`, `source varchar(16)`, `status varchar(20) DEFAULT 'matched'`, `created_at`; `UNIQUE(job_id, brigade_id)`; INDEX(customer_id), INDEX(brigade_id)

**reviews** — `id, match_id FK UNIQUE-per-author, author_id, target_type, target_id, rating smallint CHECK(1..5), text, created_at`

**premium_subscriptions** — `id, builder_id FK, plan, price numeric, status, started_at, expires_at, payment_id FK`; INDEX(builder_id, status), INDEX(expires_at)

**payments** — `id, user_id FK, type, amount numeric(12,2), currency char(3) DEFAULT 'KZT', provider, provider_ref, status, created_at`; INDEX(user_id), INDEX(status), UNIQUE(provider, provider_ref)

**advertisements** — `id, advertiser_name, image_url, target_url, placement, priority int, starts_at, ends_at, status`; INDEX(placement, status, starts_at, ends_at)

**notifications** — `id, user_id FK, type, payload jsonb, is_read bool, created_at`; INDEX(user_id, is_read, created_at DESC)

**complaints** — `id, reporter_id FK, target_type, target_id, reason, status, created_at`; INDEX(status)

**devices** — `id, user_id FK, fcm_token, device_hash, last_seen`; INDEX(user_id), INDEX(device_hash) — для анти-фрода (один device_hash → много аккаунтов = подозрительно).

**ER Diagram (текст)**

```
users 1───N user_roles
users 1───1 builder_profiles 1───N brigades 1───N brigade_portfolio
users 1───1 customer_profiles 1───N jobs 1───N job_photos
brigades N───N specializations  (brigade_specializations)
jobs N─── specializations (1)
jobs 1───N applications N───1 brigades
jobs 1───N invitations  N───1 brigades
jobs 1───N matches      N───1 brigades
matches 1───N reviews
builder_profiles 1───N premium_subscriptions ───1 payments
users 1───N payments
users 1───N notifications
users 1───N complaints
users 1───N devices
cities 1───N (builder_profiles, customer_profiles, brigades, jobs)
advertisements (standalone)
```

---

## 6. API Design (REST)

Базовый префикс `/api/v1`. Аутентификация: `Authorization: Bearer <access>`. Ответы в конверте `{ "data": ..., "error": null }`.

**Auth**
- `POST /auth/otp/request` — req `{phone}` → res `{otp_sent:true, ttl:300}`
- `POST /auth/otp/verify` — req `{phone, code}` → res `{access_token, refresh_token, user:{id, roles}}`
- `POST /auth/refresh` — req `{refresh_token}` → res `{access_token, refresh_token}`
- `POST /auth/logout` — инвалидация refresh (Redis blacklist)

**Users**
- `GET /me` → профиль + роли
- `POST /me/roles` — req `{role:"builder"}` добавить роль
- `PATCH /me` — обновить базовые поля

**Builders / Profiles**
- `POST /builder/profile` / `PATCH /builder/profile`
- `GET /builders/{id}` — публичный профиль (контакты скрыты до Match)

**Brigades**
- `POST /brigades` — req `{name,size,description,min_price,city_id,specialization_ids[]}` → res `{brigade}`
- `PATCH /brigades/{id}` , `DELETE /brigades/{id}`
- `POST /brigades/{id}/portfolio` — multipart → S3
- `GET /brigades` — поиск, query: `city_id, specialization_id, min_rating, size, premium, price_max, page, sort`
- `GET /brigades/{id}`

**Jobs**
- `POST /jobs` , `PATCH /jobs/{id}` , `POST /jobs/{id}/close`
- `GET /jobs` — лента строителя, query: `city_id, specialization_id, budget_min, sort(new/vip), page`
- `GET /jobs/{id}`
- `GET /me/jobs` — мои заказы

**Applications**
- `POST /jobs/{id}/applications` (builder) → `{application}`
- `GET /me/applications` (builder)
- `GET /jobs/{id}/applications` (customer — отклики на свой заказ)
- `POST /applications/{id}/accept` → создаёт Match
- `POST /applications/{id}/reject`

**Invitations**
- `POST /brigades/{id}/invitations` req `{job_id}` (customer)
- `GET /me/invitations` (builder)
- `POST /invitations/{id}/accept` → Match
- `POST /invitations/{id}/reject`

**Matches**
- `GET /me/matches`
- `GET /matches/{id}` → возвращает контакт + `whatsapp_link`
- `POST /matches/{id}/whatsapp-opened` — лог события (аналитика leakage)

**Premium / Payments**
- `GET /premium/plans`
- `POST /premium/subscribe` req `{plan}` → `{payment_url}`
- `POST /jobs/{id}/vip` req `{plan}` → `{payment_url}`
- `POST /payments/webhook` — провайдер → подтверждение
- `GET /me/subscriptions`

**Admin**
- `GET /admin/users` (поиск/фильтр) , `POST /admin/users/{id}/block`
- `GET /admin/complaints` , `POST /admin/complaints/{id}/resolve`
- `GET /admin/jobs?status=pending` (модерация) , `POST /admin/jobs/{id}/approve|reject`
- `GET /admin/brigades?status=pending`
- `GET /admin/stats` — агрегаты
- `POST /admin/ads` , `PATCH /admin/ads/{id}`

---

## 7. Backend Architecture (монолит, Clean Architecture)

Монолит на Go, модульный, Clean Architecture с разделением `handler → usecase → repository`. DDD — частично (агрегаты Job, Brigade, Match оправданы; полный tactical DDD на MVP избыточен — и это правильное ограничение в ТЗ).

```
sharua/
├── cmd/
│   └── api/                 # main.go — точка входа, wiring DI
├── config/                  # загрузка env, конфиг-структуры
├── migrations/              # SQL миграции (goose/golang-migrate)
├── internal/
│   ├── auth/                # OTP, JWT, refresh, middleware
│   │   ├── handler/ usecase/ repository/ domain/
│   ├── user/
│   ├── builder/             # builder_profile + brigade
│   ├── job/
│   ├── matching/            # applications, invitations, match (единый агрегат — взаимное согласие живёт здесь)
│   ├── premium/             # subscriptions, vip, payments, webhooks
│   ├── search/              # query-builder для brigades/jobs
│   ├── recommendation/      # лента (без AI)
│   ├── notification/        # FCM + in-app
│   ├── admin/
│   └── shared/              # общие value-objects (City, Phone, Money)
├── pkg/
│   ├── jwt/  otp/  storage(s3)/  cache(redis)/  logger/  validator/  ratelimit/
└── docker-compose.yml
```

**Ответственность модулей:**
- **auth** — единственный, кто знает про OTP, токены, сессии; выдаёт middleware `RequireAuth`, `RequireRole`.
- **matching** — самый важный домен: инкапсулирует правило «Match только при взаимном согласии» и переход контактов из скрытых в открытые. Здесь же — событие leakage-лога.
- **search** — изолированный конструктор SQL-фильтров, чтобы хендлеры не строили запросы.
- **recommendation** — читает из БД + Redis-кэш, склеивает ленту по весам (см. раздел 8).
- **premium** — биллинг, webhooks, идемпотентность платежей (по `provider_ref`).
- **shared** — Phone (нормализация +7), Money (KZT, без float), City.

Транспорт: `net/http` + chi/gin. Логи: zerolog. БД: pgx + sqlc или sqlx (без ORM-магии — для контроля индексов). Кэш: go-redis.

---

## 8. Recommendation System MVP (без AI)

Простой weighted-scoring, считаемый на лету + кэш в Redis (TTL 5–10 мин на сегмент город+специализация).

**Для строителя (лента вакансий) — score(Job):**
```
score = 100 * is_vip_active
      +  40 * same_city
      +  30 * matches_specialization
      +  15 * budget_fit (budget_max >= brigade.min_price)
      +  recency_bonus (новизна: max 20, убывает за 72ч)
```
Сортировка по score desc, затем created_at desc. VIP всегда наверху (это вы продали).

**Для заказчика (лента бригад) — score(Brigade):**
```
score = 100 * is_premium_active
      +  35 * same_city
      +  30 * matches_specialization (нужного для активного заказа)
      +  20 * rating_avg * 4   (рейтинг — после V2; в MVP вес 0)
      +  10 * portfolio_richness (есть фото)
      +  recency/activity_bonus (был активен за 7 дней)
```

В MVP без отзывов рейтинг = 0, поэтому ранжирование держится на premium + город + специализация + активность. **Честно: без рейтинга качество рекомендаций слабое — это аргумент ускорить Reviews из V2.**

---

## 9. Search System

Поиск = параметризованный SQL поверх индексов раздела 5 (не нужен Elasticsearch на MVP — Postgres GIN + составные индексы держат до сотен тысяч записей).

**Фильтры (бригады):** `city_id`, `specialization_id` (через join brigade_specializations), `price_max` (min_price ≤), `min_rating`, `size` (диапазон), `premium` (bool). **Сортировка:** premium-first → rating → recency.

**Фильтры (заказы):** `city_id`, `specialization_id`, `budget_min/max`, текстовый запрос (GIN tsvector, `simple`-конфигурация — для смешанного kz/ru). **Сортировка:** vip-first → new.

Кэш горячих сегментов (Алматы+отделка и т.п.) в Redis. Пагинация — keyset (по created_at, id), не OFFSET — это спасёт на росте.

---

## 10. Premium Logic — и здесь начинается жёсткая правда

**Premium Builder:** флаг `is_premium` + `premium_until`. Эффекты: вес +100 в ленте заказчиков, верх поиска, бейдж. Планы 7/30 дней.

**VIP Job:** флаг `is_vip` + `vip_until`. Эффекты: верх ленты строителей, бейдж «срочно».

**Алгоритм ранжирования:** premium/vip — аддитивный буст в score (раздел 8), не абсолютный замок — иначе при 50 premium-бригадах верх забьётся и органика умрёт. Ограничьте долю premium-слотов (например, 1 из каждых 4 позиций — органика).

**Монетизация — критика CTO (опираюсь на ваш опыт монетизации в Halyk):**

Вот в чём дыра. Premium и VIP продают **видимость**. Но видимость стоит денег только если на платформе есть **ликвидность** (много заказов и много бригад одновременно) И если пользователь **возвращается** в приложение. Ваш MVP после первого же Match выкидывает обе стороны в WhatsApp — то есть гасит причину возвращаться. Получается:

1. **Leakage / disintermediation.** Бригада, один раз получив контакт заказчика, в следующий раз попросит его написать напрямую. Платформа теряет повторную транзакцию — то самое, на чём строится LTV.
2. **Премиум без ликвидности не продаётся.** На старте бригад мало, заказов мало — «поднятие в поиске» среди 10 бригад не стоит ничего. Willingness-to-pay появляется только при дефиците внимания, которого на холодном старте нет.
3. **Реклама внутри** на MVP-трафике = копейки. Это не монетизация, это иллюзия строки в pitch deck.

**Что чинить (forward-looking):** монетизируйте не видимость, а **доступ к лиду** (pay-per-contact / pay-per-application для бригад — модель, которая реально работает у Profi.ru, YouDo, Bark). Бригада платит за возможность откликнуться / открыть контакт. Это монетизирует именно тот момент, который вы и так делаете (Match→контакт), и устойчиво к leakage, потому что деньги берутся ДО ухода в WhatsApp. Premium/VIP оставьте как апселл сверху, но ядро выручки — лиды.

---

*(![img.png](img.png)

Sprint 4 (2 нед.) — Рекомендации, Search v2, Admin v2, нагрузочное тестирование: recommendation scoring (раздел 8), GIN tsvector, фильтры рейтинга/цены/размера бригады, Complaint queue, статистика дашборд, k6/vegeta load test, security-ревью. Цель: production-ready MVP, готов к первым 100 пользователям.

11. Admin Panel
    Строится как отдельный модуль internal/admin за middleware RequireRole("admin"). UI на отдельном поддомене (React или просто Retool на старте — не тратьте спринт на кастомный UI, пока DAU < 10k).
    Блоки функциональности:
    Пользователи. Поиск по телефону/имени, просмотр профиля + ролей, блокировка (user.status = blocked; при следующем запросе 403). Бан устройства через device_hash — критично против многоаккаунтных накруток. Ручная верификация (в V2 это автомат).
    Модерация контента. Job и Brigade после создания попадают в статус pending. Admin видит очередь, открывает карточку, жмёт approve/reject (+причина). Автомодерация на спам-слова (регексп по стоп-листу) снимает ~60% очереди. Важно: не делайте пре-модерацию обязательной для всего MVP — для заказчиков можно пост-модерация, для бригад (они «витрина») — пре.
    Жалобы. Complaint queue с приоритетом (кол-во жалоб на один target). Статусы open → in_review → resolved/rejected. Резолюция = действие над target (блок/предупреждение/снятие контента).
    Оплаты. Просмотр Payment, ручная коррекция статуса (refund, failed→paid при сбое webhook), история подписок.
    Реклама. CRUD Advertisement, управление сроками и слотами (placement: feed/search), приоритет.
    Статистика (дашборд).
    DAU / MAU / новые регистрации
    Кол-во активных Job / Brigade
    Application / Invitation / Match за период
    Конверсия: Job → Application → Match (воронка)
    Leakage: Match → WhatsApp opened (%)
    Выручка: Premium продано, VIP Job продано
    Всё это — GROUP BY date SQL-запросы, кэшированные в Redis на 1–5 мин. На старте этого достаточно; Metabase/Grafana когда появятся реальные данные.

12. Security
    JWT. Access TTL = 15 мин, Refresh TTL = 30 дней. Refresh хранится в Redis (SET refresh:{jti} user_id EX 2592000) — инвалидируется при logout и при смене телефона. Rotation: при использовании refresh выдаётся новый access + новый refresh, старый refresh удаляется. Если украденный refresh используется после rotation → оба токена инвалидируются (reuse detection).
    OTP. Код 6 цифр, TTL 5 мин (Redis). Максимум 3 попытки ввода — потом блок на 15 мин. Максимум 5 OTP-запросов с одного телефона за час. Флуд по IP: rate-limit 10 req/min на /auth/otp/request через Redis sliding window.
    Rate Limiting. Глобально: 200 req/min per IP (Redis token bucket). На чувствительных эндпоинтах строже: auth — 10/min, search — 60/min, upload — 5/min. Заголовки X-RateLimit-* возвращаются клиенту.
    Телефонная верификация — единственный способ регистрации, что само по себе снижает ботов (дорого покупать SIM-карты в РК массово). Дополнительно: device_hash (fingerprint) хранится в Device — если один device_hash = N > 3 аккаунтов, флаг подозрительности для модератора.
    Защита от фейков. Профиль без портфолио и без активности 14 дней → авто-скрытие из поиска (не удаление). Жалоба N ≥ 3 → авто-флаг для модерации. Brigade.is_verified (V2 — верификация документов) закладываем поле сейчас.
    Прочее. Все uploads через pre-signed URL на MinIO (клиент льёт напрямую в S3, бэкенд не является прокси). SQL через pgx параметрически — no raw string concat, no injection. Секреты в env (.env не в репо, docker-compose через .env файл). TLS на nginx reverse proxy.

13. Non-Functional Requirements
    10 000 пользователей (MVP, первые 3–6 мес). Монолит на одной VPS (4 CPU, 8 GB RAM, 100 GB SSD — ~$40/мес на Hetzner/Beeline Cloud KZ). PostgreSQL на той же машине или отдельный managed. Redis 256 MB. Нагрузка: ~500 DAU, ~50 RPS пиковый. Бутылочное горлышко: S3-аплоад (решено pre-signed URL). Мониторинг: Prometheus + Grafana, алерты на p95 latency > 500 ms и error rate > 1%.
    100 000 пользователей (рост, 6–18 мес). Read-реплика PostgreSQL для search/feed. Redis Cluster или Sentinel. Горизонтальное масштабирование монолита за nginx upstream (2–3 инстанса). Индексы из раздела 5 держат — проверить EXPLAIN ANALYZE на реальных данных. CDN для MinIO/S3 (картинки профилей и портфолио — самый тяжёлый трафик). Ожидаемый пиковый RPS ~500, p95 латентность < 200 ms реальна.
    1 000 000 пользователей (гипотетический рост, 18+ мес). Здесь монолит упирается — но не в код, а в деплой: нельзя скейлить search и matching независимо. Миграция на сервисы по модулям (matching, search, notification — первые кандидаты). PostgreSQL: шардирование по city_id или партишн таблицы jobs/applications по created_at. Notification: выделенная очередь (Kafka/NATS). Но это V3-проблема; не переусложняйте MVP ради гипотетики.
    Узкие места системы (топ-3):

Search + recommendation feed при высоком DAU — Redis кэш сегментов обязателен с первого дня.
S3 upload latency — решено pre-signed URL, но MinIO на одном диске = single point of failure; резервная копия обязательна.
OTP SMS провайдер — SMSC.kz/Mobizon иногда лагают; заложите fallback-провайдер в интерфейс, чтобы переключить без рестарта.


14. MVP Roadmap (детально)
    Спринт 1–3 — на диаграмме выше. Sprint 4:
    ЗадачаСложностьПриоритетRecommendation scoring (weighted, Redis TTL)MMustSearch фильтры: рейтинг, цена, размерSMustGIN tsvector для текстового поискаSMustComplaint queue + Admin v2MMustk6 нагрузочный тест (target 100 RPS)SShouldSecurity review + pen-test чеклистMMustAnalytics events (leakage tracking)SMust
    Общая оценка MVP: 8 недель / 2 разработчика (Senior Go + Junior/Middle). Тестировщик на Sprint 3–4. CTO/PM покрывает архитектуру и продукт.

15. Future Versions
    V2 (3–6 мес после запуска):

Reviews & Ratings — добавляются после Match; тригер = 7 дней после match_created_at, push-уведомление. Влияет на recommendation score.
Верификация — загрузка ИИН + фото; ручная или через eGov API (доступно для казахстанских компаний).
Внутренний чат — WebSocket (gorilla/ws) или переход на Firebase Realtime; это полностью меняет leakage-проблему.
Безопасная сделка — эскроу через партнёрский банк (Kaspi, Freedom Bank, Halyk). Открывает ядро монетизации — % от сделки.
Pay-per-lead — монетизация отклика (раздел 10): Builder платит X тенге за открытие контакта после Match. Это должно быть в V2, не в V3.

V3 (12+ мес):

AI рекомендации — collaborative filtering (user×job матрица) или LLM-эмбеддинги для матчинга по описанию. Реально только при наличии данных (> 50k matches).
Страхование заказов — партнёрство со страховой компанией (NOMAD/Jusan Insurance).
B2B-слой — застройщики как Customer с multiple jobs, тендерная модель.
Рейтинг бригад с верификацией работ (фото «до/после» с геотегом и временем).


Критический анализ (CTO-вердикт)
Риски (по убыванию критичности):
R1 — Chicken-and-egg / холодный старт. Классика двустороннего маркетплейса. Без бригад нет ценности для заказчиков, без заказчиков бригады не приходят. Это убило десятки аналогичных платформ в СНГ. Решение: запускайте не платформу, а «консьерж-MVP» — первые 50–100 сделок проводит команда вручную, набирая бригады через WhatsApp-группы Алматы/Астаны. Данные и доверие важнее технологии на этом этапе.
R2 — Leakage (дезинтермедиация). Уже разобрано в разделе 10. Краткое резюме: платформа сама себя режет, отдавая контакт до монетизации. Исправляется pay-per-lead в V2 — и это нужно сделать до того, как сетевой эффект уйдёт в WhatsApp-группы.
R3 — Низкая цифровая грамотность целевой аудитории. Бригадир 40 лет из Шымкента не будет заполнять профиль, загружать портфолио и ждать откликов. Ему нужен «позвони мне» CTA. Onboarding должен быть экстремально простым: имя, город, специализация — три поля, всё. Остальное — позже, через push-уведомления.
R4 — Доверие без верификации. Без проверки бригад платформа рискует стать агрегатором мошенников. Первые 6 месяцев — ручная верификация хотя бы топ-50 бригад (созвон, фото паспорта). Это дорого, но создаёт «якорные» профили с бейджем «Проверено Sharua» — и это единственное, что заставит заказчика довериться новой платформе.
R5 — Регуляторика. Эскроу и платёжная инфраструктура требуют лицензий (или партнёрства с лицензиатом). В V1 эта проблема не существует — деньги проходят вне платформы. Но как только вы хотите % от сделки — сразу нужен юрист и, вероятно, партнёр типа Freedom Pay.
Конкуренты:
ПлатформаУгрозаКомментарийOLX.kzВысокая (сейчас)Де-факто главная площадка для строителей. Не имеет матчинга и профилей. Преимущество Sharua: специализация и UX.Profi.ru (РФ)СредняяНе работает в КЗ с 2022, но модель pay-per-lead — именно то, что нужно копировать.YouDo / KabanchikНизкаяОбщие фриланс-биржи, не заточены под стройку.Telegram-боты и группыВысокая (структурно)Не прямой конкурент, но альтернативный канал. Строители уже там. Sharua должен дать что-то, чего там нет: рейтинг, структуру, безопасность.Потенциальный Kaspi-входКритическаяЕсли Kaspi захочет сделать Kaspi Строитель — у них есть база, OTP, платёжка и доверие. Это экзистенциальная угроза. Ответ: успеть занять нишу и стать узнаваемым брендом раньше, чем они решат войти.
Вероятность успеха. Честная оценка: 20–30% без внешних инвестиций и 40–50% с правильным seed-раундом ($200–500k) и фокусом на одном городе (Алматы или Астана). Большинство двусторонних маркетплейсов умирают на chicken-and-egg, а не на технологии. Технически ТЗ написано грамотно — Go-монолит с Clean Architecture выдержит MVP и рост до 100k пользователей без переписывания. Продуктово — нужно решить leakage и onboarding до запуска, а не после.
Три способа увеличить шансы на успех:

Стартуйте в одном городе, с одной нишей. Не «вся стройка Казахстана» — а «ремонт квартир в Алматы». Ликвидность в одном сегменте > размытое присутствие по всей стране. Алматы, ремонт «под ключ» — самый платёжеспособный сегмент с самым высоким дефицитом доверия.
Монетизируйте лид, а не видимость. Pay-per-lead/pay-per-contact — это модель, при которой платформа зарабатывает именно в момент ценности (контакт состоялся), а не в момент надежды (кто-то может увидеть). Willingness-to-pay у бригады, получившей реальный лид, несравнимо выше, чем у бригады, купившей поднятие в поиске вхолодную.
Первые 100 бригад — вручную. Идите в WhatsApp-группы прорабов, на строительные рынки, в Instagram-профили отделочников. Регистрируйте их лично, помогайте заполнить профиль, берите фото работ. Эти 100 «якорных» профилей сформируют витрину, которая будет продавать платформу сама.

Название Sharua — хорошее решение. «Шаруа» в казахском несёт коннотацию трудолюбия и практического дела — именно то, что нужно строительному маркетплейсу. В регионах это считывается мгновенно; в Алматы работает как ненавязчивый локальный маркер. Держите его.