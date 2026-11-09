# Phase 0 Setup — Windows + MySQL + Copilot Free

## Prerequisites

Install:

- PHP 8.3 or newer, with extensions required by Laravel and the MySQL PDO driver.
- Composer.
- Node.js LTS and npm.
- MySQL Server (or a compatible local MySQL environment).
- Git.
- VS Code and GitHub Copilot Free.

Laravel Herd for Windows is a convenient option for a managed PHP/Composer/Node development environment. Alternatively, use the official `php.new` Windows installer and install MySQL separately. Restart PowerShell after installing tools.

Verify in a new PowerShell terminal:

```powershell
php -v
composer --version
node --version
npm --version
git --version
```

Confirm PHP includes `pdo_mysql`, `mbstring`, `openssl`, `fileinfo`, `curl`, `ctype`, `tokenizer`, `xml`, and `intl` as required by the installed dependencies:

```powershell
php -m
```

## Create the app

If the Laravel installer is not installed:

```powershell
composer global require laravel/installer
```

If `laravel` is not recognized, restart PowerShell and check Composer's global vendor `bin` directory is on PATH.

Create the project:

```powershell
cd $HOME
mkdir Code -ErrorAction SilentlyContinue
cd Code
laravel new wacrm-saas
```

In the installer prompts, choose:

1. **Starter kit:** React.
2. **Authentication provider:** choose the standard Laravel authentication option unless a documented product requirement calls for an external provider.
3. **Database:** MySQL.
4. **Testing framework:** Pest if offered; PHPUnit is also acceptable if selected consistently.
5. **Run frontend dependency installation** when prompted, if offered.

The installer prompts can change between installer versions; follow the actual choices shown rather than forcing unsupported flags.

Then:

```powershell
cd wacrm-saas
```

## Create the local database

Using MySQL CLI or your database GUI, create a dedicated development database and least-privilege user. Example SQL (change the password before running):

```sql
CREATE DATABASE wacrm_saas
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;

CREATE USER 'wacrm_dev'@'localhost' IDENTIFIED BY 'REPLACE_WITH_A_STRONG_LOCAL_PASSWORD';
GRANT ALL PRIVILEGES ON wacrm_saas.* TO 'wacrm_dev'@'localhost';
FLUSH PRIVILEGES;
```

Use a unique local password. Do not use this example password in any environment.

Update the existing `.env` file locally (do not commit it):

```dotenv
APP_NAME="WACRM SaaS"
APP_ENV=local
APP_DEBUG=true
APP_URL=http://127.0.0.1:8000

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=wacrm_saas
DB_USERNAME=wacrm_dev
DB_PASSWORD=YOUR_LOCAL_PASSWORD
```

Preserve other generated environment values. Ensure `.env` is ignored by Git.

Generate an application key only if one was not already generated:

```powershell
php artisan key:generate
```

Run migrations:

```powershell
php artisan migrate
```

## Install and verify frontend

If dependencies were not installed by the installer:

```powershell
npm install
```

Build frontend assets:

```powershell
npm run build
```

Run tests:

```powershell
php artisan test
```

Run the app using the generated Composer dev script:

```powershell
composer run dev
```

Open `http://localhost:8000` and verify the generated landing/authentication pages load. Register a local test account only if registration is enabled by the chosen starter-kit setup.

## Git setup

```powershell
git status
git add .
git commit -m "chore: initialize Laravel React foundation"
```

Before committing, verify `.env` and credentials are not staged:

```powershell
git status --short
git check-ignore .env
```

Do not proceed if `.env` is not ignored or contains any credentials staged for commit.

## Phase 0 verification gate

- [ ] `php -v` reports PHP 8.3+.
- [ ] `composer --version`, `node --version`, `npm --version`, and `git --version` work.
- [ ] `php -m` includes `pdo_mysql`.
- [ ] Laravel installer created the application with React + Inertia.
- [ ] `.env` points to the local MySQL database and is not tracked.
- [ ] `php artisan migrate` succeeds.
- [ ] `npm run build` succeeds.
- [ ] `php artisan test` succeeds.
- [ ] The app loads at `http://localhost:8000`.
- [ ] The baseline is committed with no secrets.

Stop here. Do not implement contacts, WhatsApp, CRM, campaigns, queues for product workflows, or billing in Phase 0.
