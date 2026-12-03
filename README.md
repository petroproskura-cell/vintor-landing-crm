# Лендинг гаражних воріт + міні-CRM (навчальний проєкт)

Продаючий лендинг для контекстної реклами, форми заявок, міні-CRM із живим оновленням і сповіщення на email та в Telegram. Увесь код на **TypeScript**, без runtime-залежностей (лише Node.js 20+).

```
src/
  server.ts          HTTP-сервер: сайт, API заявок, CRM, SSE
  store.ts           Сховище заявок (data/leads.json)
  seed.ts            Тестові заявки для демонстрації
  notify/mailer.ts   Відправка email через SMTP (Gmail)
  notify/telegram.ts Telegram-бот (/start, /stop, сповіщення)
  client/landing.ts  Маска телефону, UTM, квіз, відправка форм
  client/crm.ts      Інтерфейс CRM: канбан, таблиця, аналітика
public/
  index.html         Лендинг
  crm.html           CRM (доступ за паролем)
  login.html         Вхід у CRM
```

## Що вміє

**Лендинг**
- Заголовок за формулою 4U, форма заявки на першому екрані
- Квіз-калькулятор на 5 кроків (ширина → мотив → колір → автоматика → контакти)
- Таблиця «офіційний представник vs посередник vs збірні ворота»
- Блок автоматики з цінами, схема замірів, FAQ, фінальна форма, липка панель «Подзвонити» на мобільному
- Зберігає UTM-мітки і `gclid` з реклами та передає їх у CRM
- Після заявки: `dataLayer.push({event: "generate_lead"})` — на цю подію налаштовується конверсія Google Ads через GTM
- Захист від спаму: приховане поле-пастка + ліміт 5 заявок на 10 хв з однієї IP

**CRM** (`/crm`)
- Канбан із перетягуванням між статусами: Нова → В роботі → Замір → КП → Оплачено → Встановлено / Відмова
- Таблиця з сортуванням, пошук, фільтри за джерелом, менеджером і періодом
- Картка заявки: статус, менеджер, сума, нотатки, кнопки дзвінка / Viber / Telegram
- Аналітика: воронка, заявки по днях, джерела, ключові слова Google Ads, форми
- **Живе оновлення**: нова заявка з'являється в CRM миттєво зі звуком і спливаючим повідомленням
- Експорт у CSV (відкривається в Excel), кнопка «Скинути демо-дані»
- Біля кожної заявки — системна нотатка, чи дійшли email і Telegram

## Запуск локально

```bash
npm install
cp .env.example .env      # заповніть значення
npm run build
npm start
```
Сайт: http://localhost:3000 · CRM: http://localhost:3000/crm

При першому запуску CRM заповнюється тестовими заявками (позначені «тест»). Перезаповнити: `npm run seed` або кнопка в CRM.

## Налаштування сповіщень

### Email (Gmail)
1. Увімкніть двоетапну перевірку в акаунті Google, з якого надсилатимуться листи.
2. Створіть «Пароль додатка»: https://myaccount.google.com/apppasswords
3. У `.env`: `SMTP_USER=ваша.пошта@gmail.com`, `SMTP_PASS=пароль додатка (16 символів)`.
Листи приходять на `LEAD_EMAIL_TO` (можна кілька адрес через кому).

### Telegram
1. `TELEGRAM_BOT_TOKEN` у `.env` — токен від @BotFather.
2. Запустіть сервер і напишіть своєму боту **/start** — чат автоматично підпишеться на заявки.
   Так може підписатися кожен менеджер. **/stop** — відписатися.
3. Кожну нову заявку бот надсилає всім підписаним чатам.

## Розгортання на Hetzner (Docker)

1. Створіть сервер Ubuntu 24.04 (CX22 достатньо). Направте A-запис домену на IP сервера.
2. Підключіться і встановіть Docker:
   ```bash
   ssh root@IP_СЕРВЕРА
   curl -fsSL https://get.docker.com | sh
   ```
3. Завантажте проєкт (git clone або `scp -r`), перейдіть у папку:
   ```bash
   cd vintor
   cp .env.example .env && nano .env        # PUBLIC_URL=https://ваш-домен, паролі, SMTP, токен
   nano Caddyfile                           # впишіть свій домен
   mkdir -p data && chown 1000:1000 data    # контейнер працює від користувача node (uid 1000)
   docker compose up -d --build
   ```
4. Готово: `https://ваш-домен` — сайт, `https://ваш-домен/crm` — CRM. HTTPS-сертифікат Caddy отримає сам.

Корисне:
```bash
docker compose logs -f app       # логи (видно, чи пішли email/Telegram)
docker compose up -d --build     # оновити після змін
cp data/leads.json backup.json   # резервна копія заявок
```

### Без Docker (systemd)
```bash
apt install -y nodejs npm   # або Node 22 з nodesource
npm install && npm run build
# /etc/systemd/system/vintor.service:
# [Service]
# WorkingDirectory=/opt/vintor
# ExecStart=/usr/bin/node dist/server.js
# Restart=always
systemctl enable --now vintor
```
Перед ним поставте nginx або Caddy для HTTPS.

## Безпека
- Змініть `CRM_PASSWORD` і `SESSION_SECRET` перед публікацією.
- Файл `.env` не комітьте в git (він уже в `.gitignore`).
- Для реального бізнесу файлове сховище варто замінити на SQLite/PostgreSQL і додати окремі акаунти менеджерів.

## Автооновлення на сервері
Сервер кожні 5 хвилин перевіряє архів `vintor-landing-crm.tar.gz` у цьому репозиторії. Якщо архів змінився — розпаковує його і перезапускає сайт (`/opt/vintor-update.sh`, лог у `/var/log/vintor-update.log`). Файли `.env` і папка `data/` при цьому не змінюються.
