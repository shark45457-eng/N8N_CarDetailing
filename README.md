# Car Detailing Telegram Bot (n8n)

Telegram-бот для студии автодетейлинга. Принимает заявки от клиентов в свободной форме, уточняет недостающие данные, проверяет дату и телефон, записывает заявку в Google Sheets и уведомляет администратора.

Учебный проект на **n8n** (self-hosted, Docker) с использованием LLM (Google Gemini).

## Что умеет

- Понимает заявку из обычного текста: услуга, автомобиль, дата и время, телефон.
- Доспрашивает недостающее, помнит контекст диалога (Postgres Chat Memory).
- **Одна заявка = одна строка** в Google Sheets, статусы `open` и `done`.
- Проверяет дату в workflow, а не в модели: не в прошлом, рабочие дни и часы, целый час.
- Проверяет телефон (9-15 цифр) и нормализует номер.
- Проверяет занятость слота среди подтверждённых заявок.
- Отделяет заявки от остальных сообщений (приветствия, благодарности, грубость): строки в таблицу не создаются.
- Уведомляет администратора о полной заявке.
- Защита от спама: лимит сообщений в минуту на клиента и ограничение длины текста.
- Резервный ответ клиенту при сбое модели и отдельный Error Workflow с уведомлением в Telegram.

## Как это работает

```
Telegram Trigger
  -> Edit Fields
  -> Count messages (Postgres) -> Rate limit -> Allowed?
  -> If (есть текст, не команда)
  -> Get open order (Google Sheets)
  -> Prepare order
  -> AI Agent (Gemini + Postgres Chat Memory + Structured Output Parser)
  -> Check slot -> Slot result -> Validate date (дата, телефон)
  -> Build row -> Save order (Append or Update по order_id)
  -> Reply to client -> Is complete? -> Notify admin
```

Модель только извлекает данные и пишет ответ. Решения (заявка полная или нет, слот занят или нет, дата и телефон корректны) принимает сам workflow.

## Стек

- n8n (Docker)
- Google Gemini (чат-модель)
- Google Sheets (хранение заявок)
- PostgreSQL (память диалога и журнал лимитов)
- ngrok (постоянный публичный адрес для вебхука Telegram)

## Структура репозитория

```
workflows/car-detail.json   экспорт workflow (без секретов)
sql/rate_log.sql            таблица для лимита сообщений
prompts/system-message.md   системный промпт агента
code/validate-date.js       проверка даты и телефона
code/rate-limit.js          логика лимита сообщений
docker/commands.md          команды запуска контейнеров
```

## Запуск

Нужны Docker Desktop, аккаунт ngrok со статическим доменом, бот от BotFather, ключ Gemini API и таблица в Google Sheets.

### 1. Сеть и контейнеры

```bash
docker network create n8n-net

docker run -d --name postgres --restart unless-stopped --network n8n-net \
  -e POSTGRES_USER=n8n -e POSTGRES_PASSWORD=<DB_PASSWORD> -e POSTGRES_DB=n8n_memory \
  -v pg_data:/var/lib/postgresql/data postgres:16

docker run -d --name n8n --restart unless-stopped --network n8n-net -p 5678:5678 \
  -v n8n_data:/home/node/.n8n \
  -e WEBHOOK_URL=https://<NGROK_DOMAIN>/ \
  -e N8N_HOST=<NGROK_DOMAIN> -e N8N_PROTOCOL=https -e N8N_PROXY_HOPS=1 \
  -e GENERIC_TIMEZONE=Europe/Warsaw -e TZ=Europe/Warsaw \
  n8nio/n8n

docker run -d --name ngrok --restart unless-stopped --network n8n-net \
  -e NGROK_AUTHTOKEN=<NGROK_AUTHTOKEN> \
  ngrok/ngrok:latest http --url=<NGROK_DOMAIN> n8n:5678
```

### 2. Таблица для лимита сообщений

```bash
docker exec postgres psql -U n8n -d n8n_memory -f /dev/stdin < sql/rate_log.sql
```

### 3. Google Sheets

Создайте лист `Orders` с заголовками в первой строке:

```
order_id | chat_id | username | created_at | updated_at | status | category | car | phone | datetime | summary
```

Колонки `order_id`, `chat_id`, `phone` и `datetime` поставьте в формат **Plain text**.

### 4. Настройка n8n

1. Откройте `https://<NGROK_DOMAIN>`, импортируйте `workflows/car-detail.json`.
2. Создайте credentials: Telegram (токен бота), Google Sheets (OAuth), Google Gemini (API key), Postgres (host `postgres`, база `n8n_memory`).
3. Укажите свой Google Sheet и `chat_id` администратора в ноде `Notify admin`.
4. Подключите Error Workflow в настройках workflow.
5. Включите переключатель **Active**.

## Пример диалога

```
Клиент: ку, ауди а6, химчистка, 2 декабря в 12
Бот:    Здравствуйте! Принял заявку на химчистку Audi A6 на 2 декабря в 12:00.
        Подскажите, пожалуйста, номер телефона для подтверждения записи.
Клиент: +48 123 456 789
Бот:    Спасибо! Заявка принята, мы свяжемся с вами для подтверждения.
```

После этого в таблице одна строка со статусом `done`, администратор получает уведомление.

## Безопасность и данные

- Токены, ключи и пароли не хранятся в репозитории. Credentials живут в n8n.
- В таблице хранятся телефоны клиентов: ограничьте доступ к ней.
- Для реальных клиентов используйте платный тариф Gemini API (условия по данным отличаются от бесплатного) и учитывайте требования RODO/GDPR.
- Делайте резервную копию тома `n8n_data`, в нём лежит ключ шифрования credentials.

## Ограничения и планы

- Проверка занятости слота по точному совпадению времени, длительность работ не учитывается.
- Сообщения об ошибках даты и телефона отправляются на русском.
- Планы: лист с прайсом и услугами, Google Calendar вместо проверки по таблице, напоминания клиентам, обработка фото и голосовых, передача диалога менеджеру.
