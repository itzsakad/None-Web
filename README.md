# NONE WEB

A platform for building restaurant and café websites and digital menus. Each place gets a public page, a menu in Armenian, Russian and English, and a QR code for the tables. Everything is managed from one studio with a liquid glass interface (light and dark themes).

Русская версия ниже / [Russian version below](#none-web-по-русски).

## What is in version 1.0

- Accounts with argon2 password hashing, short-lived access tokens and rotating refresh tokens in an httpOnly cookie
- Roles: owner, manager, editor. Every restaurant is private to its organization (tested)
- Menu: categories, dishes, photos, prices, allergens, translations (hy / ru / en), per-restaurant currency (AMD by default)
- Website builder: three templates (Ember, Fresh, Noir), colors, fonts, sections you can show, hide and reorder, live phone preview, draft and publish
- Public page at `/r/<name>` that works well on phones, with a language switcher
- QR code (SVG and PNG) for the public page, visit statistics split by site and QR
- Photo uploads are re-encoded to WebP (type and size checked)
- PostgreSQL with Alembic migrations, daily backups, one-command install

Not in 1.0 yet: AI Studio, online payments, mobile app, drag-and-drop page editor. The code is structured so they can be added later.

## Install on a server (Ubuntu or Debian)

1. Copy the project folder to the server, for example to `/opt/none-web`.
2. Run:

   ```bash
   cd /opt/none-web
   sudo ADMIN_EMAIL=you@example.com bash deploy/install.sh
   ```

   The script installs Docker if needed, creates `.env` with random secrets, starts PostgreSQL, the API and the web app, creates your first account and sets up nightly backups. The login is printed at the end and saved in `first-login.txt`.
3. The app listens on `127.0.0.1:8090`. For a public address with HTTPS point a domain to the server, open ports 80 and 443 (also in your cloud firewall), then run:

   ```bash
   sudo bash deploy/https.sh your-domain.example you@example.com
   ```

### Replacing an older NONE WEB on the same server

The old prototype used SQLite and the same port. Stop it first, without removing its data volume:

```bash
cd /opt/NONE-WEB && sudo docker compose stop
```

Then install the new version in a different folder. The prototype data was demo data and is not migrated.

### Everyday commands

| Task | Command |
| --- | --- |
| Update after replacing the files | `./deploy/update.sh` |
| Backup now | `./deploy/backup.sh` (files go to `backups/`) |
| Restore the database | `./deploy/restore.sh backups/db-....sql.gz` |
| Create another owner | `docker compose exec -e NW_PASSWORD='long-password' backend python -m app.cli create-user EMAIL` |
| Close public sign-up | set `ALLOW_REGISTRATION=false` in `.env`, then `docker compose up -d` |
| Logs | `docker compose logs -f backend` |

## Development

```bash
# backend (Python 3.12+)
cd backend && pip install -r requirements.txt
NONE_WEB_ENV=test python -m pytest              # SQLite
TEST_DATABASE_URL=postgresql+psycopg://user@localhost/db python -m pytest   # PostgreSQL

# run the API (needs a database and JWT_SECRET with 32+ characters)
export DATABASE_URL=sqlite:///./dev.db JWT_SECRET=$(openssl rand -hex 32)
alembic upgrade head && uvicorn app.main:app --reload

# studio (Node 22)
cd apps/web && npm install && npm run dev       # proxies /api to 127.0.0.1:8000
```

## Good to know

- The public page is a single-page app, so search engines see it later than server-rendered pages. Server rendering is the natural next step if SEO matters.
- The menu on the public page is always live. Publishing freezes the site design and texts, not the dishes.
- Login rate limiting is kept in memory per worker, which is fine for one server.
- See [SECURITY.md](SECURITY.md) for how to report a problem.

---

# NONE WEB по-русски

Платформа для сайтов и цифровых меню ресторанов и кафе. У каждого заведения есть публичная страница, меню на армянском, русском и английском и QR-код для столов. Всё управляется из одной студии в стиле liquid glass, есть светлая и тёмная темы.

## Что есть в версии 1.0

- Аккаунты: пароли в argon2, короткий токен доступа и обновляемый refresh-токен в httpOnly cookie
- Роли: владелец, менеджер, редактор. Данные каждого заведения закрыты от остальных (есть тесты)
- Меню: категории, блюда, фото, цены, аллергены, переводы (hy / ru / en), своя валюта у заведения (по умолчанию AMD)
- Конструктор сайта: три шаблона (Ember, Fresh, Noir), цвета, шрифты, разделы можно скрывать и менять местами, предпросмотр на телефоне, черновик и публикация
- Публичная страница `/r/<название>` для телефонов с переключателем языка
- QR-код (SVG и PNG), статистика посещений отдельно по сайту и по QR
- Фото перекодируются в WebP, тип и размер проверяются
- PostgreSQL, миграции Alembic, ночные бэкапы, установка одной командой

Пока нет: AI Studio, онлайн-платежей, мобильного приложения, редактора с перетаскиванием. Код устроен так, чтобы их можно было добавить.

## Установка на сервер (Ubuntu или Debian)

1. Скопируйте папку проекта на сервер, например в `/opt/none-web`.
2. Выполните:

   ```bash
   cd /opt/none-web
   sudo ADMIN_EMAIL=you@example.com bash deploy/install.sh
   ```

   Скрипт ставит Docker (если его нет), создаёт `.env` со случайными секретами, запускает PostgreSQL, API и сайт, создаёт первый аккаунт и включает ночные бэкапы. Логин и пароль выводятся в конце и сохраняются в `first-login.txt`.
3. Приложение слушает `127.0.0.1:8090`. Для публичного адреса с HTTPS направьте домен на сервер, откройте порты 80 и 443 (и в облачном файрволе тоже) и выполните:

   ```bash
   sudo bash deploy/https.sh your-domain.example you@example.com
   ```

### Если на сервере стоит старая версия

Прототип использовал SQLite и тот же порт. Остановите его, не удаляя данные:

```bash
cd /opt/NONE-WEB && sudo docker compose stop
```

Новую версию ставьте в другую папку. Данные прототипа были демонстрационными и не переносятся.
