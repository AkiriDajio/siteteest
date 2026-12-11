# Нейронка

Сайт нейросетевого ассистента: React + Vite на фронтенде и маленький Node-сервер (`server/index.js`),
который проксирует запросы к модели Claude. Ключ API хранится только на сервере и в браузер не попадает.

Без ключа сайт работает в **демо-режиме** с заготовленными ответами.

## Быстрый старт на своём компьютере

Нужен Node.js 18+.

```bash
npm install
cp .env.example .env     # впишите ANTHROPIC_API_KEY (можно оставить пустым — будет демо)
npm run dev              # сайт: http://localhost:5173
```

## Как запустить в сеть

Сервер один: он и отдаёт сайт, и обрабатывает `/api/chat`. Подойдёт любой хостинг с Node.js.

### Вариант 1. Render (проще всего, есть бесплатный тариф)

1. Загрузите проект на GitHub (папки `node_modules`, `dist` и файл `.env` игнорируются через `.gitignore`).
2. На render.com: **New → Blueprint** (подхватит `render.yaml`) или **New → Web Service** и вручную:
   - Build Command: `npm install && npm run build`
   - Start Command: `npm start`
3. В разделе **Environment** добавьте `ANTHROPIC_API_KEY` (и по желанию `VITE_CONTACT_EMAIL`).
   `VITE_CONTACT_EMAIL` нужен при сборке, поэтому после его добавления сделайте redeploy.
4. Через пару минут сайт будет доступен по адресу вида `https://neuronka.onrender.com`.
   HTTPS выдаётся автоматически. Свой домен подключается в **Settings → Custom Domains**.

На бесплатном тарифе сервис «засыпает» после простоя, и первый запрос идёт около минуты.

Railway и Fly.io настраиваются так же: те же две команды и те же переменные окружения.

### Вариант 2. Свой сервер (VPS, Ubuntu)

```bash
# один раз: Node.js 20, pm2 и nginx
sudo apt install -y nginx && sudo npm i -g pm2

git clone <ваш-репозиторий> neuronka && cd neuronka
cp .env.example .env && nano .env        # впишите ключ
npm install && npm run build
pm2 start npm --name neuronka -- start   # порт 3001
pm2 save && pm2 startup
```

nginx (`/etc/nginx/sites-available/neuronka`), затем `sudo certbot --nginx -d ваш-домен.ru` для HTTPS:

```nginx
server {
  server_name ваш-домен.ru;
  location / {
    proxy_pass http://127.0.0.1:3001;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_buffering off;   # чтобы ответ приходил потоком
  }
}
```

### Только статика (GitHub Pages, Netlify)

Не подойдёт для реальной модели: на статическом хостинге нет сервера, а ключ нельзя класть в браузерный код.
Сайт откроется, но будет в демо-режиме.

## Настройки (переменные окружения)

| Переменная | По умолчанию | Что делает |
|---|---|---|
| `ANTHROPIC_API_KEY` | — | Ключ API. Без него демо-режим |
| `ANTHROPIC_MODEL` | `claude-sonnet-5-5` | Какая модель отвечает |
| `DAILY_LIMIT` | `30` | Сообщений в сутки с одного IP |
| `MINUTE_LIMIT` | `8` | Сообщений в минуту с одного IP |
| `VITE_CONTACT_EMAIL` | — | Почта для кнопок «Профи» и «Команда» (задаётся при сборке) |
| `PORT` | `3001` | Порт сервера (хостинги задают сами) |

Характер ассистента задаётся в `SYSTEM` в `server/index.js`.

## Структура

- `server/index.js` — API чата (стриминг, лимиты, проверка входных данных) и раздача сайта
- `src/components/Chat.jsx` — чат: стриминг ответа, «Стоп», история в браузере, «Новый диалог», блоки кода
- `src/components/NetworkCanvas.jsx` — анимированная схема сети
- `src/data/content.js` — тексты, тарифы, вопросы и демо-ответы
- `src/styles.css` — стили, светлая и тёмная темы

## Что стоит знать

- Лимиты хранятся в памяти сервера и сбрасываются при перезапуске. Для серьёзной нагрузки нужны Redis и авторизация.
- Каждое сообщение стоит денег на вашем ключе API. Поставьте месячный лимит расходов в консоли Anthropic.
- Кнопки платных тарифов ведут на почту: оплаты и аккаунтов в проекте нет.
