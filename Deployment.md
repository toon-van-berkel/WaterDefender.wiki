![Deployment — Hosting, application updates and background services](assets/banners/server.png)

[Environments](#environment-layout) · [Initial deployment](#first-deployment-on-a-new-server) · [Background tasks](#background-tasks) · [Update](#updating-an-existing-deployment) · [Recovery](#operational-checks-and-recovery)

## Deployment

### Environment layout

The current hosting setup uses an Ubuntu 26.04 LTS x86-64 server running Nginx, PHP 8.5-FPM, SQLite and two independent Laravel installations. PHP 8.5.4, Composer 2.9.5, Nginx 1.28.3, Node 26.14.0 and npm 11.21.3 were observed on the server. Use the repository's Volta pins for reproducible local frontend development; CI currently uses PHP 8.4 and Node 22, so the version matrix is not identical.

| Environment | Branch    | External endpoint                                    | Internal Reverb port |
| ----------- | --------- | ---------------------------------------------------- | -------------------- |
| Development | `develop` | [dev.waterdefender.eu](https://dev.waterdefender.eu) | 8081                 |
| Production  | `main`    | [waterdefender.eu](https://waterdefender.eu)         | 8080                 |

```mermaid
flowchart LR
    A[Browser] -->|HTTPS| B[Nginx]
    B -->|PHP-FPM| D[Development Laravel]
    B -->|PHP-FPM| P[Production Laravel]
    B -->|WebSocket proxy| R1[Development Reverb]
    B -->|WebSocket proxy| R2[Production Reverb]
    D --> DB1[(Development SQLite)]
    P --> DB2[(Production SQLite)]
    D --> S[Stripe API]
    P --> S
    S -->|Signed webhook| B
    D --> M[SMTP relay]
    P --> M
```

### First deployment on a new server

1. Install Git, PHP 8.5 CLI and FPM with the PDO SQLite, cURL, DOM/XML, mbstring, intl and ZIP extensions, Composer, Node/npm, Nginx and Certbot. Install additional PHP extensions required by Composer's platform check.
2. Create separate application directories and a deployment user with access to the repository. Clone the appropriate branch into each directory. Give the PHP-FPM process read access to application code and write access to `storage`, `bootstrap/cache` and the SQLite database directory/file (including journal files). Do not make the project or database world-writable.
3. Create an independent `.env` and empty SQLite database for each environment. Set the application URL and environment. Use `APP_ENV=production` and `APP_DEBUG=false` for production and disable public debug output for externally reachable development environments.
4. Install dependencies, generate an application key **only for a new environment**, migrate, and build assets:

```bash
composer install --no-interaction --prefer-dist --optimize-autoloader
php artisan key:generate # new environment only
touch database/database.sqlite # new database only
php artisan migrate --force
npm ci
npm run build
```

Set environment values before migrating and building. Never regenerate an existing application key: it protects encrypted data and signed URLs. Never run `migrate:fresh` on a deployed database.

5. Configure Nginx to serve only the application's `public/` directory, route missing paths to `index.php` with the query string, and forward PHP requests to PHP 8.5-FPM. Deny hidden-file access except ACME challenges. Obtain and renew HTTPS certificates using Certbot. Configure `/app` as a WebSocket-upgrade reverse proxy to the correct environment's local Reverb port.
6. Configure separate Stripe credentials, permanent monthly product ID and webhook signing secret for each environment. Register `https://<environment-domain>/stripe/webhook` with the events listed in [Stripe Configuration](https://github.com/toon-van-berkel/WaterDefender/wiki/Stripe-Configuration#7-register-a-hosted-webhook-endpoint). Use sandbox credentials for both public demonstration and development environments. Configure SMTP for permitted delivery and rebuild Vite assets after any public Reverb or Stripe configuration changes.
7. Run Reverb as a supervised service. The existing deployments use systemd with an application working directory, `php artisan reverb:start --no-interaction`, automatic restart and environment-specific ports. Bind it to loopback and expose only the TLS reverse proxy. The hosted SMTP relay uses a separate supervised SSH tunnel; a replacement environment may instead use its authorized SMTP provider.

Example settings for an HTTPS environment with an internal Reverb listener (adjust the host, credentials and port):

```dotenv
APP_ENV=production
APP_DEBUG=false
APP_URL=https://example.com
DB_CONNECTION=sqlite
SESSION_DRIVER=database
CACHE_STORE=database
QUEUE_CONNECTION=database
BROADCAST_CONNECTION=reverb
REVERB_SERVER_HOST=127.0.0.1
REVERB_SERVER_PORT=8080
REVERB_HOST=127.0.0.1
REVERB_PORT=8080
REVERB_SCHEME=http
REVERB_APP_ID=
REVERB_APP_KEY=
REVERB_APP_SECRET=
VITE_REVERB_APP_KEY="${REVERB_APP_KEY}"
VITE_REVERB_HOST=example.com
VITE_REVERB_PORT=443
VITE_REVERB_SCHEME=https
MAIL_MAILER=smtp
MAIL_HOST=127.0.0.1
MAIL_PORT=2525
STRIPE_KEY=
STRIPE_SECRET=
STRIPE_WEBHOOK_SECRET=
STRIPE_MONTHLY_DONATION_PRODUCT_ID=
```

The mail host and port above are an example of a local relay; configure the actual authorized service. Do not reuse example credentials, and keep private keys, API secrets, the database and `.env` out of the public repository.

### Background tasks

The database queue supports asynchronous jobs. The current donation email service sends synchronously and chat broadcasts use `ShouldBroadcastNow`; neither requires a queue worker. Supervise `php artisan queue:work` if asynchronous jobs are introduced or dispatched. Configure a separate Laravel scheduler invocation for each environment, for example a cron entry running the following as the deployment user every minute:

```cron
* * * * * cd /path/to/application && /usr/bin/php artisan schedule:run >> /dev/null 2>&1
```

The application schedules `donations:cleanup-checkouts` daily at 03:00 UTC. It verifies abandoned Stripe sessions before removing unnecessary donor snapshots. To inspect eligibility without purging data:

```bash
php artisan donations:cleanup-checkouts --dry-run
php artisan schedule:list
```

The server inspection on 16 December 2026 found running Reverb and SMTP services, no dedicated Laravel queue or scheduler process and no application entries in the inspected cron and timer locations. The queue is not required for the synchronous mail or chat flows. Install scheduler supervision to execute the registered cleanup task.

### Updating an existing deployment

The current server-side update script targets either environment, pulls changes (including a hard reset of tracked files), installs Composer and npm dependencies, builds Vite+ assets, runs database migrations and reapplies file permissions. The repository defines a CI-success SSH deployment workflow for `develop`. The current server also has a script target for production. The audited repository contains no production deployment workflow. The inspected server had no application cron entry in the checked locations.

For a safer controlled update, run the following from the correct checkout as the deployment user, after validating CI and taking a consistent database backup. This is a recommended procedure, not a verbatim copy of the running script:

```bash
git pull --ff-only
composer install --no-interaction --prefer-dist --optimize-autoloader
npm ci
npm run build
php artisan migrate --force
php artisan optimize:clear
php artisan queue:restart # only when queue workers are running
```

Restart the appropriate Reverb service after deploying changes; restart other long-running application services as needed. Verify `php artisan migrate:status`, the `/up` health endpoint, login, a sandbox donation on development, email delivery and WebSocket connections. Keep each environment's database, key and credentials intact. Rollback must account for database compatibility; restoring SQLite requires a consistent backup and an agreed recovery window. Never blindly reset or overwrite persisted data.

### Operational checks and recovery

The audited repository has no scheduled application backup or tested restoration workflow. Before handover, establish and test a consistent SQLite backup and restore process, preserve the environment's application key securely, and agree a rollback procedure. The deployment workflow does not itself guarantee that the server checks out the exact tested commit; verify the deployed revision.

The default framework single and daily log channels use `storage/logs/laravel.log`; actual server log destinations and retention are environment-specific. The application also stores activity and email-delivery records separately. The `/up` route is not a comprehensive Stripe, SMTP or Reverb health check.

The checkout cleanup dry run still contacts Stripe. Run it only against the intended sandbox. See [Troubleshooting](https://github.com/toon-van-berkel/WaterDefender/wiki/Troubleshooting) for diagnostic checks.

[Wiki home](https://github.com/toon-van-berkel/WaterDefender/wiki) · [Repository README](https://github.com/toon-van-berkel/WaterDefender#readme)
