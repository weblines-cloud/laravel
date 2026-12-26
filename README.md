# Laravel starter

[![Deploy on Weblines](https://img.shields.io/badge/Deploy%20on-Weblines-25e07a?style=for-the-badge)](https://console.weblines.ir/deploy?repo=https://github.com/weblines-cloud/laravel)

A minimal Laravel (PHP 8.4) starter, ready to deploy on [Weblines Cloud](https://weblines.ir).

- Listens on `0.0.0.0` and the `PORT` env var (default `3000`), which is what Weblines expects.
- `GET /health` answers `200` for health checks.
- Builds from the `Dockerfile` in this repo.
- **Set `APP_KEY`** in the app's environment variables (`php artisan key:generate --show`). Without it a temporary key is used and sessions reset on every restart.
- The default SQLite database lives in the container and is reset on redeploy. For real data, link a Weblines database (MySQL, MariaDB or PostgreSQL): the platform sets `DATABASE_URL`, and the app picks the driver from it. Drivers `pdo_mysql` and `pdo_pgsql` are installed.
- `php artisan migrate --force` runs at every start.
- Runs with `php artisan serve --no-reload` and 4 PHP workers (`PHP_CLI_SERVER_WORKERS`), fine for small and medium apps.
- Front-end assets are built with Vite in the Docker build (`public/build`), so `@vite` works in any view.
- Trusts the platform proxy (`bootstrap/app.php`), so `url()`, `route()` and redirects use `https://`.
## Deploy

Click **Deploy on Weblines** above, or in the console: **New service → Custom app → Git repo**, paste `https://github.com/weblines-cloud/laravel`, keep port `3000`.

## Run locally

```bash
composer install
cp .env.example .env && php artisan key:generate
php artisan serve --port=3000
```

---

<div dir="rtl">

## قالبِ Laravel

قالبِ آماده‌ی Laravel (PHP 8.4) برای دیپلوی روی [ابر وب‌لاینز](https://weblines.ir).

- روی `0.0.0.0` و پورتِ متغیرِ `PORT` گوش می‌دهد (پیش‌فرض `3000`)؛ همان چیزی که وب‌لاینز انتظار دارد.
- مسیرِ `/health` برای بررسیِ سلامت جوابِ `200` می‌دهد.
- با `Dockerfile` ِ همین ریپو build می‌شود.
- **متغیرِ `APP_KEY` را حتماً در تنظیماتِ اپ بگذارید** (با `php artisan key:generate --show`). بدونِ آن کلیدِ موقت ساخته می‌شود و با هر ری‌استارت، کاربرها خارج می‌شوند.
- دیتابیسِ پیش‌فرضِ SQLite داخلِ کانتینر است و با هر دیپلوی پاک می‌شود. برای دادهٔ واقعی یک دیتابیسِ وب‌لاینز (MySQL، MariaDB یا PostgreSQL) لینک کنید؛ پلتفرم `DATABASE_URL` را می‌گذارد و اپ درایور را از روی آن انتخاب می‌کند. درایورهای `pdo_mysql` و `pdo_pgsql` نصب‌اند.
- در هر شروع `php artisan migrate --force` اجرا می‌شود.
- با `php artisan serve --no-reload` و ۴ پردازش PHP اجرا می‌شود؛ برای اپ‌های کوچک و متوسط کافی است.
- فایل‌های فرانت با Vite داخلِ build ِ Docker ساخته می‌شوند (`public/build`)، پس `@vite` در هر view کار می‌کند.
- پروکسیِ پلتفرم trust شده است (`bootstrap/app.php`)، پس `url()`، `route()` و ریدایرکت‌ها `https://` می‌سازند.
### دیپلوی

روی دکمه‌ی **Deploy on Weblines** بزنید، یا در کنسول: **سرویس جدید ← اپلیکیشن ← گیت**، آدرسِ `https://github.com/weblines-cloud/laravel` را بدهید و پورت را `3000` بگذارید.

</div>

