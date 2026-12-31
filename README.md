# ![Cheburcheck Logo](website/static/favicon.svg) Cheburcheck.ru

[Cheburcheck.ru](https://cheburcheck.ru) — open-source сервис для проверки доменов и IP-адресов на наличие в списках блокировок Роскомнадзора, ограничений CDN и сетевых проблем. Проект объединяет проверку по регулярно обновляемым базам, распределённые сетевые probes и сбор отчётов из разных сетей.

## Возможности

- Проверка доменов и IP-адресов по локально обновляемым наборам данных.
- DNS-разрешение через DNS-over-HTTPS Quad9.
- Сопоставление IP-адресов и сетей с базами CDN и блокировок.
- Распределённые Cheburcheck Probe: проверка доступности из разных регионов и сетей.
- Передача заданий и результатов через MQTT.
- Отображение результатов в веб-интерфейсе и потоковая доставка результатов probe через Server-Sent Events (SSE).
- Формирование пользовательских отчётов и белого списка на основе данных Reporter.
- API для обычной проверки, запуска probes, получения статуса и статистики.

## Как устроен проект

Backend написан на Rust с использованием [Rocket.rs](https://rocket.rs/). Frontend — приложение SvelteKit с SSR, запускаемое отдельным Node.js-сервисом. Nginx является входной точкой и маршрутизирует запросы между frontend, backend и MQTT WebSocket listener.

### Основные компоненты

| Каталог / компонент | Назначение |
| --- | --- |
| `querying` | Логика проверки целей, DNS и сопоставления с базами |
| `website` | Rocket HTTP API, бизнес-логика, авторизация и интеграции |
| `frontend` | SvelteKit SSR-интерфейс |
| `probe` | Распределённый сетевой сканер [Cheburcheck Probe](probe/README.md) |
| `reporter` | [Cheburcheck Reporter](reporter/README.md) и отправка отчётов |
| `reports` | Общие структуры и протоколы данных |
| `rmqtt` | MQTT-брокер и конфигурация HTTP authentication/ACL plugin |
| `website/migrations` | Миграции PostgreSQL |
| `website/clickhouse` | Схема и запросы аналитического хранилища ClickHouse |

### Технологии

- **Rust** — backend, проверки и probe.
- **Rocket.rs** — HTTP API и серверные обработчики.
- **PostgreSQL** — operational data: reporters, API keys и служебные записи.
- **ClickHouse** — записи запросов, probe-результаты и аналитика.
- **SvelteKit / TypeScript** — SSR frontend.
- **Nginx** — reverse proxy и WebSocket proxy.
- **RMQTT** — MQTT broker для заданий и результатов probes.
- **Cloudflare Turnstile** — проверка браузерного доступа к запуску probes.
- **Quad9 DoH** — DNS-over-HTTPS резолвер.

## Как выполняется проверка

### Обычная проверка

1. Пользователь вводит домен или IP в веб-интерфейсе.
2. Frontend отправляет запрос в `/api/v1/check`.
3. Backend разрешает домен и проверяет цель по загруженным наборам данных.
4. Результат, сетевые сведения и доступная статистика возвращаются frontend в JSON.

### Распределённая проверка через probes

1. Backend формирует запись проверки и подписанный Check Context.
2. Frontend получает идентификатор контекста и запрашивает `/api/v1/probe/<id>`.
3. Endpoint проверяет Check Context, затем авторизует запрос API-ключом или Cloudflare Turnstile. Для адресного запуска конкретного probe используется его scanner token.
4. Backend применяет rate limiting, выбирает доступные probes и публикует задания через MQTT.
5. Probes выполняют сетевые проверки из своих сетей и публикуют результаты.
6. Backend принимает результаты и передаёт их браузеру через SSE-события `started`, `result` и `done`.

Адресный scanner token ограничивает запрос одним соответствующим probe и не даёт выбрать публичный набор сканеров.

## Авторизация и credentials

В проекте нет единой пользовательской системы входа с OAuth2, refresh tokens или браузерными сессиями. Используются отдельные механизмы доступа для API, браузерных проверок, probes, Reporter и администрирования.

### Probe API Key

Постоянный ключ для доступа к API запуска распределённых проверок и получения баланса кредитов.

Запрос к probe endpoint использует заголовок:

```http
Authorization: Bearer YOUR_API_KEY
```

Ключ создаётся административным API. Формат выданного секрета — `cheburcheck_<random>`. В PostgreSQL сохраняется SHA-256-хеш, исходный токен возвращается только при создании. В таблице также хранятся название, дата создания, срок действия, дата отзыва и количество кредитов.

Проверка ключа выполняется по хешу и учитывает оба условия:

- `revoked_at IS NULL`;
- `expires_at IS NULL OR expires_at > now()`.

Поддерживаются операции выпуска, просмотра метаданных, отзыва и пополнения кредитов. При допуске запроса с Probe API Key rate limiter блокирует строку ключа через `SELECT ... FOR UPDATE`, проверяет срок действия и отзыв, затем списывает один кредит в той же транзакции. Если кредитов нет, применяется отдельный бесплатный rate limit для этого ключа; отклонённые запросы кредит не списывают. Список ключей не содержит исходных секретов. Ответы с ключами и балансом устанавливают `Cache-Control: no-store`.

Проверить баланс:

```http
GET /api/v1/credits
Authorization: Bearer YOUR_API_KEY
```

Пример ответа:

```json
{
  "credits": 100
}
```

### Cloudflare Turnstile

Браузер может пройти Turnstile вместо использования постоянного Probe API Key. Frontend получает одноразовый challenge token и передаёт его как `turnstile_token` при запросе probe endpoint.

Backend отправляет token и серверный `TURNSTILE_SECRET` в Cloudflare Siteverify. Успешного ответа недостаточно: сервер также проверяет action `probe` и hostname из списка `TURNSTILE_HOSTNAMES`. Токены ограничены по длине и не отправляются на повторную проверку автоматически, поскольку Cloudflare использует одноразовые токены.

### Scanner token и Probe credentials

Каждый зарегистрированный probe получает `PROBE_ID` и `PROBE_TOKEN`. На стороне брокера probe подключается с:

- username: `probe`;
- client ID: значение `PROBE_ID`;
- password: значение `PROBE_TOKEN`.

Website проверяет соответствие ID и токена записи в `reporters` и обновляет `last_connected_at`. MQTT ACL отдельно разрешает только предусмотренные операции и топики. Scanner token, переданный в query-параметре probe HTTP endpoint, используется для адресации одного сканера; он отличается от Probe API Key и Turnstile token.

Практические инструкции по установке и хранению `PROBE_TOKEN` приведены в [probe/README.md](probe/README.md).

### Agency / Reporter token

Endpoint `POST /agency/report` принимает отчёт в формате MessagePack. Request Guard извлекает token из заголовка `Authorization`, находит запись в `reporters` и передаёт идентификатор Reporter обработчику отчёта.

В текущей реализации Reporter token хранится в PostgreSQL как значение токена, а не как хеш Probe API Key. Это отдельный механизм авторизации; его не следует путать с Probe API Key.

### MQTT authentication и ACL

RMQTT запрещает anonymous connections. HTTP authentication plugin вызывает:

- `POST /mqtt/auth` — проверка учётных данных и идентификация probe;
- `POST /mqtt/acl` — проверка доступа к конкретной MQTT-операции и топику.

Таким образом, успешное подключение не предоставляет автоматического доступа ко всем топикам. Для обычного probe backend проверяет существование reporter, тип операции, принадлежность топика и видимость probe. Отдельно поддерживается административное MQTT-подключение.

### Административный HTTP API

Маршруты `/api/v1/admin/*` используют Request Guard `Admin`. Он сравнивает Bearer-секрет из заголовка `Authorization` с переменной окружения `MQTT_ADMIN_PASSWORD`. Это общий административный секрет, а не индивидуальные пользовательские аккаунты.

### Check Context JWT

Для передачи контекста проверки backend выпускает JWT с алгоритмом HS256. Claims содержат `query_id`, цель проверки, IP, audience `check-context`, время выпуска и expiration. Срок действия — 24 часа. Подпись создаётся и проверяется с помощью `CHECK_CONTEXT_SECRET`, который должен содержать не менее 32 байт.

Этот JWT защищает целостность метаданных проверки. Он не является пользовательской сессией, не содержит Reporter credentials и не предоставляет права выбора привилегированного probe.

### Краткая таблица секретов

| Credential | Где используется | Проверка / хранение |
| --- | --- | --- |
| Probe API Key | `Authorization: Bearer` для probe API | SHA-256 в `probe_api_keys`, срок действия и отзыв |
| Turnstile token | Браузерный запуск probe | Одноразовая проверка Cloudflare Siteverify |
| Turnstile secret | Backend → Cloudflare | `TURNSTILE_SECRET` в окружении backend |
| Probe token | MQTT-подключение probe | Сопоставление с записью `reporters` |
| Scanner token | Адресный запуск одного probe | Поиск соответствующего reporter |
| Agency token | `POST /agency/report` | Текущее значение хранится в `reporters.token` |
| MQTT admin token | Административное подключение к MQTT | `MQTT_ADMIN_TOKEN` |
| Admin HTTP password | `/api/v1/admin/*` | `MQTT_ADMIN_PASSWORD` |
| Check Context secret | Подпись JWT проверки | `CHECK_CONTEXT_SECRET`, минимум 32 байта |

Не добавляйте реальные credentials, токены или секреты в Git. Для probe используйте защищённые env-файлы/системные настройки с ограниченными правами. В production используйте защищённые TLS/WSS-соединения для внешнего MQTT-трафика и HTTPS для HTTP API.

## HTTP-маршруты

Основные маршруты регистрируются в `website/src/main.rs`:

| Маршрут | Назначение |
| --- | --- |
| `/api/v1/check` | Обычная проверка цели |
| `/api/v1/probe/<id>` | Запуск распределённой проверки и SSE-результаты |
| `/api/v1/credits` | Баланс Probe API Key |
| `/api/v1/healthcheck` | Проверка работоспособности |
| `/api/v1/status` | Системный статус |
| `/api/v1/nodes` | Статистика узлов |
| `/api/v1/admin/*` | Административные операции |
| `/api/v1/probe-updates/*` | Проверка и загрузка обновлений probes |
| `/agency/report` | Загрузка Reporter-отчёта |
| `/mqtt/auth` | MQTT authentication callback |
| `/mqtt/acl` | MQTT ACL callback |
| `/whitelist/*` | Экспорт и статистика белого списка |

Маршруты frontend и backend проксируются через Nginx. `/api/v1/*`, `/agency/*`, `/whitelist/*` и `/install-probe.sh` направляются в Rocket; `/mqtt` — в WebSocket listener RMQTT; остальные запросы — в SvelteKit SSR. Для SSE в Nginx отключена буферизация API-ответов.

## Списки и источники данных

Для проверки используются наборы [123jjck/cdn-ip-ranges](https://github.com/123jjck/cdn-ip-ranges), [antifilter.download](https://antifilter.download/) и [antifilter.network](https://antifilter.network). Наборы регулярно загружаются и кешируются локально. Собственные отчёты Reporter используются для формирования белого списка.

## Запуск через Docker Compose

Требуются Docker Engine и Docker Compose plugin.

1. Подготовьте переменные окружения, используемые в `docker-compose.yaml`.
2. Укажите доступ к PostgreSQL и ClickHouse.
3. Задайте случайный секрет `CHECK_CONTEXT_SECRET` длиной не менее 32 байт.
4. Для браузерного запуска probes задайте `TURNSTILE_SECRET` и `TURNSTILE_HOSTNAMES`.
5. Задайте административные секреты `MQTT_ADMIN_TOKEN` и `MQTT_ADMIN_PASSWORD`.
6. Запустите сервисы:

```sh
docker compose up --build -d
```

По умолчанию Nginx слушает `http://localhost:8080`. Порт можно изменить через `HTTP_PORT`:

```sh
HTTP_PORT=80 docker compose up --build -d
```

В Compose используются сервисы:

- `nginx` — публичная HTTP-точка входа;
- `frontend` — SvelteKit SSR;
- `website` — Rocket API;
- `rmqtt` — MQTT broker.

PostgreSQL и ClickHouse должны быть доступны по адресам, заданным в `DATABASE_URL` и `CLICKHOUSE_URL`; в текущем Compose эти базы не объявлены как сервисы.

### Основные переменные окружения backend

| Переменная | Назначение |
| --- | --- |
| `DATABASE_URL` | Подключение к PostgreSQL |
| `CLICKHOUSE_URL` | Подключение к ClickHouse |
| `CHECK_CONTEXT_SECRET` | Секрет подписи Check Context JWT (не менее 32 байт) |
| `TURNSTILE_SECRET` | Секрет Cloudflare Turnstile |
| `TURNSTILE_HOSTNAMES` | Разрешённые hostname через запятую |
| `MQTT_ADMIN_TOKEN` | Административный MQTT credential |
| `MQTT_ADMIN_PASSWORD` | Общий секрет HTTP Admin API |
| `MQTT_HOST`, `MQTT_PORT` | Адрес MQTT broker для backend |
| `PROBE_CONFIG_PATH` | Путь к конфигурации probes |
| `NODE_STATS_KEY` | Ключ доступа к node statistics |
| `API_RATE_LIMIT_RPM` | Лимит обычного API |
| `PROBE_RATE_LIMIT_RPM` | Базовый лимит запуска probes |
| `PROBE_CREDIT_RATE_LIMIT_RPM` | Лимит запросов с Probe API Key |
| `PROBE_TURNSTILE_RATE_LIMIT_RPM` | Лимит запросов с Turnstile |
| `PROBE_RESPONSE_CACHE_SECONDS` | Время кеширования probe-результатов |
| `PROBES_PER_QUERY` | Максимальное число probes на запрос; 0 — без ограничения |
| `DATABASE_CACHE_DIR` | Каталог локального кеша баз |
| `DATABASE_RETRY_INTERVAL_SECONDS` | Интервал повтора загрузки после ошибки |

Полный список параметров и значения по умолчанию следует сверять с `docker-compose.yaml` и соответствующими `from_env()` в коде.

## Документация компонентов

- [Cheburcheck Probe](probe/README.md) — установка, настройка, обновления и эксплуатация probe.
- [Cheburcheck Reporter](reporter/README.md) — Reporter и отправка отчётов.
- [Website API](website/README.md) — backend и настройки ClickHouse connection pool.
- [API authorization](https://cheburcheck.ru/kb/api#authorization) — пользовательская документация API.

## Разработка и тесты

Для запуска тестов Website из корня репозитория:

```sh
SQLX_OFFLINE=true cargo test --locked -p website
```

Некоторые интеграционные тесты требуют отдельные PostgreSQL/ClickHouse окружения. См. [website/README.md](website/README.md).

## Вклад

Если хотите помочь проекту — создавайте issue или pull request.

Если хотите поддержать разработку финансово:

- TON: `UQAACsiwpGryjP-kqp4TJPAWpXytuB6M_puuO0Cg5zNvaSJW`

## Контакты

Вопросы и предложения: [support@cheburcheck.ru](mailto:support@cheburcheck.ru).
