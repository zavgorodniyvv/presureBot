# CLAUDE.md

## Проект

presureBot — Telegram-бот для учёта артериального давления. Пользователь фотографирует экран тонометра, бот распознаёт показания через OpenAI (vision, строгая JSON-схема), серию замеров сводит в одно значение и пишет в MongoDB (кластер Atlas, база `pressurebot`, коллекция `measurements`). По запросу рисует PNG-график.

## Структура

- `cmd/bot/` — точка входа, чтение env, цикл обновлений (каждое обновление в своей горутине)
- `internal/bot/` — обработчики Telegram; серии замеров хранятся в памяти (теряются при рестарте), автосохранение по `SESSION_TIMEOUT`
- `internal/pressure/` — `Reading`/`Measurement`, проверка диапазонов, `Average` (1–2 замера — среднее, ≥3 — первый отбрасывается), `Trend` (экспоненциально взвешенное по времени среднее, `TREND_HALF_LIFE`)
- `internal/pills/` — расписание таблеток по дням недели (`ParseSchedule`, «вс,вт,чт 04:30; пн,ср 06:30»), окно напоминаний на день
- `internal/bot/pills.go` — напоминания: тик каждые 30 с, повтор каждые `PILL_REPEAT` до `PILL_CUTOFF`, потом одно финальное; состояние дня в Mongo `pill_days` (переживает рестарт); расписание — в `settings`, без него напоминаний нет; `/pills` — расписание и пропуски
- `internal/access/` — список разрешённых пользователей и админ, без зависимости от Telegram и базы (переносится в другие боты); Mongo-реализация `Store` — в `internal/storage` (коллекция `allowed_users`, `_id` — Telegram ID)
- `internal/bot/admin.go` — запрос доступа от незнакомца (админу кнопки «Разрешить/Отклонить», не чаще раза в сутки), `/newuser` (ID числом или пересланное сообщение), `/users`, `/deluser`; меню команд админа — через `setMyCommands` со scope его чата
- `internal/recognize/` — клиент OpenAI Chat Completions (без SDK)
- `internal/storage/` — mongo-driver v2, индекс `(user_id, measured_at)` создаётся при старте; удаление измерения мягкое — поле `deleted_at` (`List` такие пропускает), кнопка «↩️ Вернуть запись» его снимает
- `internal/chart/` — gonum/plot: красное верхнее, синее нижнее, пунктир — тренд, серые вертикали — границы суток (на периодах > 92 дней — границы месяцев); фон — зоны давления по AHA/ACC 2025 (зелёная <120/80, жёлтая 120–139/80–89, красная ≥140/90): ниже 100 — пороги нижнего, выше — верхнего; пропуски таблеток — серые полосы поверх зон
- `internal/logging/` — маскирование секретов в логах (взято из GymBot)
- `deploy/` — compose и `.env.example` для `~/bots/presurebot/` на домашнем сервере (`slavco@10.100.102.28`); обновление — `~/bots/update-bot.sh presurebot`

## Команды

Go лежит в `~/sdk/go1.26.2/bin` (в неинтерактивных шеллах добавлять в PATH).

```bash
go test ./...                     # тесты; storage пропускается без TEST_MONGODB_URI
CHART_OUT=/tmp/chart.png go test ./internal/chart   # посмотреть пример графика
go build ./cmd/bot
```

Интеграционный тест хранилища:
```bash
docker run -d --rm --name mongo-test -p 57017:27017 mongo:7
TEST_MONGODB_URI='mongodb://localhost:57017' go test ./internal/storage
```

## Переменные окружения

Обязательные: `TELEGRAM_TOKEN`, `MONGODB_URI`, `OPENAI_API_KEY`. `ADMIN_USER_ID` — администратор (доступ всегда, `/newuser`, `/users`, `/deluser`, запросы доступа с кнопкой). `ALLOWED_USER_IDS` (через запятую) — при старте добавляются в `allowed_users`, если их там нет; основной список — в базе.
Необязательные: `PILL_SCHEDULE` (при старте переносится в базу тем, у кого расписания нет, но есть история `pill_days`; остальным пишется «выключено» — у новых пользователей напоминаний нет), `PILL_CUTOFF` (12:00), `PILL_REPEAT` (10m), `MONGODB_DATABASE` (pressurebot), `OPENAI_MODEL` (gpt-6-luna), `TZ` (Asia/Jerusalem), `TREND_HALF_LIFE` (72h), `SESSION_TIMEOUT` (20m).

## Соглашения

Комментарии и тексты для пользователя — на русском. Ошибки, которые могут содержать URL с токеном, пользователю не показывать — только в лог.
