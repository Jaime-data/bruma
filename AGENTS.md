# AGENTS.md

## Cursor Cloud specific instructions

This is a **Laravel 12 + Filament 3.3** app ("bruma"): a restaurant website with a public
front-end (Blade + Vite/Tailwind/Alpine/Swiper) and a Filament admin panel at `/admin`
for managing menu ("Carta") PDFs. Runtime toolchain: **PHP 8.3** and **Composer**
(installed by the environment build), **Node 22**, and **SQLite** as the default database.

### Services and how to run them
The canonical dev commands live in `composer.json` (`scripts.dev`) and `package.json`
(`scripts.dev` = `vite`). While working locally, run two processes:
- Laravel HTTP server: `php artisan serve --host=0.0.0.0 --port=8000` (serves the site and `/admin`).
- Vite dev server: `npm run dev` (asset bundling / HMR).

There is also a combined `composer run dev` (concurrently runs serve + queue + pail + vite),
but in the cloud VM running the two processes above separately is simpler and gives clearer logs.

### Lint / test / build
- Lint (Laravel Pint): `./vendor/bin/pint` (use `--test` to only report). Note: the repo
  currently has pre-existing Pint style issues in `app/Filament/...`, `lang/ca/*`, and
  `routes/web.php`; these are not environment problems.
- Tests (PHPUnit): `php artisan test` (config in `phpunit.xml`, uses an isolated test env).
- Front-end production build: `npm run build`.

### Non-obvious gotchas
- **Composer malware block (important):** `laravel-lang/http-statuses` (a transitive dep of
  `laravel-lang/common`) was hit by a May 2026 supply-chain attack that rewrote tags
  `v1.0.0`–`v3.4.5`. The version pinned in `composer.lock` is `3.10.3`, which is a
  post-incident **clean** release (verified: no `autoload.files` injection, no
  `src/helpers.php`, no C2 references). Composer still applies a historical package-level
  malware flag, so `composer install` requires a **scoped** allow for just this one package
  (`composer config --global --json policy.malware.ignore '["laravel-lang/http-statuses"]'`).
  This is handled by the environment update script. Do **not** disable malware blocking
  globally, and do not widen the ignore list.
- **First-run setup (already baked into the snapshot):** if `.env`, an app key, or
  `database/database.sqlite` are ever missing, recreate them with:
  `cp .env.example .env && php artisan key:generate && touch database/database.sqlite && php artisan migrate --graceful && php artisan storage:link`.
- **Admin login:** a Filament user exists for local testing — `admin@example.com` / `password`.
  Create more with `php artisan make:filament-user`.
- **File uploads:** menu PDFs are stored on the `public` disk under `storage/app/public/menus`
  and served via the `public/storage` symlink (`php artisan storage:link`). The symlink must
  exist for uploaded menu PDFs to be viewable.
