![Troubleshooting — Configuration, payment, assets and service diagnostics](assets/banners/troubleshooting.png)

Use these checks in the affected environment; do not expose credentials or donor data. Hosted diagnostics have not been run.

| Symptom                                | Likely cause                                            | Diagnostic                                                                                                      |
| -------------------------------------- | ------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| SQLite migration failure               | SQLite path must exist and be writable                  | Inspect `config/database.php`, file permissions and `php artisan migrate:status`                                |
| Missing application key                | Encryption and signed links depend on `APP_KEY`         | Check whether a key is configured without printing it                                                           |
| Stripe checkout initialization failure | Missing server secret or monthly product ID             | Check configuration presence without displaying values; `StripePaymentService.php`; `StripeCheckoutService.php` |
| Webhook HTTP 400                       | Invalid payload or signature                            | Check matching listener signing configuration and endpoint; `StripeWebhookController.php`                       |
| Webhook HTTP 500                       | Missing webhook secret or downstream exception          | Review application logs securely; `StripeWebhookController.php`                                                 |
| Monthly product rejected               | Configured product ID absent or Stripe rejects request  | Check `STRIPE_MONTHLY_DONATION_PRODUCT_ID` presence; verify actual product in Stripe separately                 |
| Reverb connection failure              | Browser and server address, TLS or credentials mismatch | Compare `config/reverb.php` with `resources/js/echo.js`                                                         |
| SMTP failure                           | Transport configuration or delivery exception           | Inspect `email_logs` status and application logs; `EmailDeliveryService.php`                                    |
| Missing Vite manifest                  | Assets not built or hot server unavailable              | `npm run build` in the intended environment; inspect `vite.config.js`                                           |
| PHP compatibility failure              | Locked dependencies require compatible PHP              | `php -v`; `composer check-platform-reqs`                                                                        |
| Node tooling mismatch                  | CI and Volta versions differ                            | `node --version`; `npm --version`; inspect `package.json`                                                       |
| Scheduled cleanup absent               | Scheduler not running externally                        | `php artisan schedule:list`; inspect approved scheduler configuration                                           |
| Unexpected queue behavior              | Driver differs or worker absent                         | Inspect `config/queue.php`; verify worker supervision                                                           |

### Local service commands

```bash
php artisan reverb:start
php artisan queue:work
php artisan schedule:list
php artisan route:list
docker compose ps
```

`docker compose ps` checks the Mailpit container (`compose.yaml`).

Avoid printing complete environment files, secret-bearing configuration or donor records during troubleshooting.

[Wiki home](https://github.com/toon-van-berkel/WaterDefender/wiki) · [Repository README](https://github.com/toon-van-berkel/WaterDefender#readme)
