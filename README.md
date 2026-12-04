# Car Detailing Telegram Bot (n8n)

Telegram-бот для студии автодетейлинга. Принимает заявки в свободной форме, отвечает на вопросы о ценах по прайс-листу, уточняет недостающие данные, проверяет дату и телефон, записывает заявку в Google Sheets, уведомляет администратора и напоминает клиентам о визите за сутки.

Учебный проект на **n8n** (self-hosted, Docker) с использованием LLM (Google Gemini).

## Что умеет

- Понимает заявку из обычного текста: услуга, автомобиль, дата и время, телефон.
- Доспрашивает недостающее и помнит контекст диалога (Postgres Chat Memory).
- **Одна заявка = одна строка** в Google Sheets, статусы `open` и `done`.
- **Отвечает на вопросы о ценах** по листу `Services`: агент читает прайс через инструмент `get_price_list`. Цены называются только «от», точную стоимость определяет мастер после осмотра. Цены меняются прямо в таблице, workflow трогать не нужно.
- **Напоминания клиентам** за сутки до визита (отдельный workflow).
- Проверяет дату в workflow, а не в модели: не в прошлом, рабочие дни и часы, целый час.
- Проверяет телефон (9-15 цифр) и нормализует номер.
- Проверяет занятость слота среди подтверждённых заявок.
- Отделяет заявки от остальных сообщений (приветствия, благодарности, грубость): строки в таблицу не создаются.
- Уведомляет администратора о полной заявке.
- Защита от спама: лимит сообщений в минуту на клиента (журнал в Postgres) и ограничение длины текста.
- Резервный ответ клиенту при сбое модели.

## Как это работает

Основной workflow (`car-detail.json`):

```
Telegram Trigger
  -> Edit Fields
  -> Count messages (Postgres) -> Rate limit -> Allowed?
  -> If (есть текст, не команда)
  -> Get open order (Google Sheets)
  -> Prepare order
  -> AI Agent (Gemini + Postgres Chat Memory + Structured Output Parser + get_price_list)
  -> Is order? -- нет --> ответ клиенту (цены, уточнение)
  -> Check slot -> Slot result -> Validate date (дата, телефон)
  -> Build row -> Save order (Append or Update по order_id)
  -> Reply to client -> Is complete? -> Notify admin
```

Workflow напоминаний (`car-detail-reminders.json`):

```
Schedule Trigger (ежедневно, 18:00 Europe/Warsaw)
  -> Get orders (status = done)
  -> Filter: визит завтра и reminded пусто
  -> Send reminder (Telegram)
       -> успех: Mark reminded (записывает время в колонку reminded)
       -> ошибка: уведомление администратору
```

Модель только извлекает данные и пишет ответ. Решения (заявка полная или нет, слот занят или нет, дата и телефон корректны, кому и когда напомнить) принимает сам workflow.

## Стек

- n8n (Docker)
- Google Gemini (чат-модель)
- Google Sheets (заявки и прайс-лист), доступ через Service Account
- PostgreSQL (память диалога и журнал лимитов)
- ngrok (постоянный публичный адрес для вебхука Telegram)

## Структура репозитория

```
workflows/car-detail.json              основной workflow (без секретов)
workflows/car-detail-reminders.json    напоминания клиентам
sql/rate_log.sql                       таблица для лимита сообщений
prompts/system-message.md              системный промпт агента
code/validate-date.js                  проверка даты и телефона
code/rate-limit.js                     логика лимита сообщений
docker/commands.md                     команды запуска контейнеров
```

## Запуск

Нужны Docker Desktop, аккаунт ngrok со статическим доменом, бот от BotFather, ключ Gemini API и проект в Google Cloud.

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
docker exec -i postgres psql -U n8n -d n8n_memory < sql/rate_log.sql
```

### 3. Google Sheets

Создайте таблицу с двумя листами.

**Orders**, заголовки в первой строке:

```
order_id | chat_id | username | created_at | updated_at | status | category | car | phone | datetime | summary | reminded
```

Колонки `order_id`, `chat_id`, `phone`, `datetime`, `reminded` поставьте в формат **Plain text**.

**Services** (прайс-лист):

```
service | category | duration_h | price_from_pln | description
```

### 4. Доступ к Google (Service Account)

1. В Google Cloud создайте Service Account и скачайте JSON-ключ. Ключ хранится только в credentials n8n, в репозиторий его добавлять нельзя.
2. Включите Google Sheets API и Google Drive API.
3. Откройте доступ к таблице для email сервисного аккаунта (роль Editor).
4. В n8n создайте credential **Google Service Account API** и укажите его во всех нодах Google Sheets.

Service Account не требует экрана согласия OAuth, а токен не истекает через 7 дней, как у приложения в статусе Testing.

### 5. Настройка n8n

1. Откройте `https://<NGROK_DOMAIN>`, импортируйте оба workflow из папки `workflows/`.
2. Создайте credentials: Telegram (токен бота), Google Service Account, Google Gemini (API key), Postgres (host `postgres`, база `n8n_memory`).
3. Укажите свою таблицу в нодах Google Sheets и `chat_id` администратора в нодах уведомлений (`<ADMIN_CHAT_ID>`).
4. В тексте напоминания укажите реальный телефон студии.
5. В **Settings** каждого workflow выставьте **Timezone: Europe/Warsaw** и подключите Error Workflow.
6. Включите переключатель **Active** у обоих workflow.

## Пример диалога

```
Клиент: сколько стоит химчистка салона?
Бот:    Полная химчистка салона от 400 злотых, около 4 часов. Точную стоимость
        назовёт мастер после осмотра автомобиля. Хотите записаться?
Клиент: да, audi a6, завтра в 12
Бот:    Принял заявку на химчистку Audi A6 на завтра в 12:00.
        Подскажите, пожалуйста, номер телефона для подтверждения записи.
Клиент: +48 123 456 789
Бот:    Спасибо! Заявка принята, мы свяжемся с вами для подтверждения.
```

После этого в таблице одна строка со статусом `done`, администратор получает уведомление, а накануне визита в 18:00 клиент получает напоминание. (Цены в примере условные.)

## Безопасность и данные

- Токены, ключи и пароли в репозитории не хранятся. Credentials живут в n8n, JSON-ключ сервисного аккаунта в репозиторий не попадает.
- В экспорте workflow личные данные заменены заглушками (`<ADMIN_CHAT_ID>`, `<SHEET_ID>`).
- Таблицу открывайте только сервисному аккаунту и нужным людям, не по ссылке для всех: в ней телефоны клиентов.
- Для реальных клиентов используйте платный тариф Gemini API (условия по данным отличаются от бесплатного) и учитывайте требования RODO/GDPR.
- Делайте резервную копию тома `n8n_data`, в нём ключ шифрования credentials.

## Ограничения и планы

- Проверка занятости слота по точному совпадению времени, длительность работ не учитывается.
- Ответ клиента на напоминание попадает в основного бота и создаёт новую заявку. Планируется отмена и перенос записи.
- Сообщения об ошибках даты и телефона и текст напоминания отправляются на русском.
- Напоминание не дойдёт до клиента, который заблокировал бота (администратор получит уведомление).
- Планы: отмена и перенос записи, Google Calendar вместо проверки по таблице, пересылка фото администратору, передача диалога менеджеру, список незакрытых заявок для администратора.