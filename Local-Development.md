![Local Development — Requirements, installation and environment configuration](assets/banners/terminal.png)

[Install](#installation) · [Run locally](#run-locally) · [Update](#updating-an-existing-installation) · [Mailpit](#mailpit--email-testing) · [Stripe](#stripe-payment-testing) · [Commands](#available-commands) · [Configuration](#configuration)

## Getting Started

### Requirements

- Git
- PHP 8.5 for local development; the Composer lockfile requires PHP 8.4.1 or later. Install PHP extensions required by Composer, including PDO SQLite, cURL, DOM/XML, mbstring, intl and ZIP.
- Composer
- Node.js 26.13.1
- npm 12.2.3

Volta pins Node and npm.

#### Optional development tools

- Docker with Docker Compose — local email testing.
- Stripe CLI — local payment and webhook testing.
- Stripe Sandbox account access — required when testing donation functionality.

### Installation

```bash
git clone https://github.com/toon-van-berkel/WaterDefender.git
cd WaterDefender
[ -f database/database.sqlite ] || touch database/database.sqlite
composer run setup
```

PowerShell database creation: `if (!(Test-Path database/database.sqlite)) { New-Item -ItemType File database/database.sqlite }`.

> [!IMPORTANT]
> `composer run setup` installs dependencies, creates `.env` if missing, generates a key, migrates and builds assets. New installations only.

Configure Reverb if the required environment variables are missing:

```bash
php artisan reverb:install
```

For HTTP development set `BROADCAST_CONNECTION=reverb`, `VITE_REVERB_HOST=127.0.0.1`, `VITE_REVERB_PORT=8080`, `VITE_REVERB_SCHEME=http` once in `.env`.

<details>
<summary><b>Manual installation</b></summary>

<br />

```bash
composer install
cp .env.example .env
php artisan key:generate
touch database/database.sqlite
php artisan migrate
php artisan reverb:install
npm install
npm run build
```

For Windows PowerShell, replace the `cp` and `touch` commands with:

```powershell
Copy-Item .env.example .env
if (!(Test-Path database/database.sqlite)) { New-Item -ItemType File database/database.sqlite }
```

Before running the migration command, create `database/database.sqlite` if it does not exist.

</details>

### Run locally

```bash
composer run dev
```

If Reverb is not started by the development script, run it
in a separate terminal:

```bash
php artisan reverb:start
```

Optional: `php artisan queue:work` for asynchronous jobs (chat and mail are synchronous); `php artisan schedule:work` for scheduled cleanup.

Open the URL printed by the development server; the HTTP examples use [localhost:8000](http://localhost:8000).

<details>
<summary><b>Running with Laravel Herd</b></summary>

<br />

Ensure Herd uses PHP 8.5:

```bash
herd use 8.5
herd restart
```

Secure the `waterdefender.test` domain through Herd and configure
the following variables in `.env`:

```dotenv
APP_URL=https://waterdefender.test

BROADCAST_CONNECTION=reverb

REVERB_HOST=waterdefender.test
REVERB_PORT=8080
REVERB_SCHEME=https
```

For secure Vite WebSocket connections, ensure `vite.config.js`
uses the correct TLS certificate and HMR configuration.

Inside the Laravel Vite plugin:

```javascript
detectTls: 'waterdefender.test',
```

Inside the Vite server configuration:

```javascript
hmr: {
    host: 'waterdefender.test',
    protocol: 'wss',
},
```

Start the following services in separate terminals (a queue worker is optional for asynchronous jobs):

```bash
npm run dev
```

```bash
php artisan reverb:start --hostname=waterdefender.test
```

```bash
php artisan queue:work
```

Open [waterdefender.test](https://waterdefender.test) in your browser.

</details>

### Updating an existing installation

After pulling changes:

```bash
composer install
npm install
php artisan migrate
php artisan optimize:clear
```

Compare `.env.example` and restart affected services.

### Local Development Services

#### Mailpit — Email Testing

Start Docker and Mailpit to inspect local email without sending it to real recipients:

```bash
docker compose up -d mailpit
```

Configure the following variables in `.env`:

```dotenv
MAIL_MAILER=smtp
MAIL_SCHEME=smtp
MAIL_HOST=127.0.0.1
MAIL_PORT=1025
MAIL_USERNAME=null
MAIL_PASSWORD=null
MAIL_FROM_ADDRESS="no-reply@waterdefender.eu"
MAIL_FROM_NAME="${APP_NAME}"
```

Ensure `MAIL_URL` does not override the local SMTP configuration.

Open the Mailpit inbox at
[localhost:8025](http://localhost:8025).

Check the container status:

```bash
docker compose ps
```

Stop the container when it is no longer required:

```bash
docker compose stop mailpit
```
#### Stripe payment testing

See [Stripe Configuration](https://github.com/toon-van-berkel/WaterDefender/wiki/Stripe-Configuration) for all Dashboard settings, test keys, products, webhook events and CLI instructions.

## Development

### Available Commands

| Command                        | Description                           |
| :----------------------------- | :------------------------------------ |
| `composer run setup`           | Initialize the application            |
| `composer run dev`             | Start the development environment     |
| `composer run test`            | Run the complete quality check suite  |
| `composer run lint`            | Format PHP code                       |
| `composer run lint:check`      | Validate code formatting              |
| `composer run types:check`     | Run static analysis                   |
| `composer run ci:check`        | Run CI checks                         |
| `npm run dev`                  | Start the frontend development server |
| `npm run build`                | Build production assets               |
| `npm run format`               | Format frontend code using Prettier   |
| `php artisan migrate`          | Execute pending migrations            |
| `php artisan reverb:start`     | Start the WebSocket server            |
| `php artisan queue:work`       | Process background jobs               |
| `docker compose up -d mailpit` | Start the local email server          |
| `docker compose stop mailpit`  | Stop the local email server           |
| `docker compose ps`            | Check container status                |
| `stripe login`                 | Authenticate the Stripe CLI           |
| `stripe listen`                | Listen for Stripe webhook events      |

### Quality checks

`composer run test` clears config cache and runs Pint, PHPStan and PHP tests. CI: PHP 8.4 / Node 22, main/develop pushes and PRs. Run JavaScript and browser checks separately. See [Automated Tests](https://github.com/toon-van-berkel/WaterDefender/wiki/%5BDoD%5D-Automated-tests) for test categories, test execution and browser coverage, and the [Definition of Done](https://github.com/toon-van-berkel/WaterDefender/wiki/Definition-of-Done) for the complete review checklist.

## Configuration

Set in `.env`:

```dotenv
DB_CONNECTION=sqlite

SESSION_DRIVER=database
CACHE_STORE=database
QUEUE_CONNECTION=database

BROADCAST_CONNECTION=reverb
```

Laravel Reverb requires the following environment variables:

```dotenv
REVERB_APP_ID=
REVERB_APP_KEY=
REVERB_APP_SECRET=

REVERB_HOST=localhost
REVERB_PORT=8080
REVERB_SCHEME=http

VITE_REVERB_APP_KEY="${REVERB_APP_KEY}"
VITE_REVERB_HOST="${REVERB_HOST}"
VITE_REVERB_PORT="${REVERB_PORT}"
VITE_REVERB_SCHEME="${REVERB_SCHEME}"
```

Generate the required credentials using `php artisan reverb:install`.
The credential values must not be empty.

> [!IMPORTANT]
> Never commit a populated `.env` file or hardcode sensitive credentials.

After changing the environment configuration, run:

```bash
php artisan optimize:clear
```

Restart Vite and Reverb when their environment variables change.

## Contributing

Create a feature or fix branch, follow the [Definition of Done](https://github.com/toon-van-berkel/WaterDefender/wiki/Definition-of-Done) and submit a pull request with the relevant test evidence.

See [Accounts & Seeders](https://github.com/toon-van-berkel/WaterDefender/wiki/Accounts-and-Seeders) for isolated synthetic data, factory states and initial administrator provisioning. For common setup problems, use [Troubleshooting](https://github.com/toon-van-berkel/WaterDefender/wiki/Troubleshooting).

[Wiki home](https://github.com/toon-van-berkel/WaterDefender/wiki) · [Repository README](https://github.com/toon-van-berkel/WaterDefender#readme)
