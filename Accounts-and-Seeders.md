![Accounts & Seeders — Test data, factories and initial staff provisioning](assets/banners/accounts-and-seeders.png)

## Seed local demo data

> [!WARNING]
> Run seeders only with `APP_ENV=local` or `testing` against an isolated, disposable database. Do not seed a hosted database.

```bash
php artisan db:seed
php artisan db:seed --class=ActivityLogSeeder
```

Run only the seeder you need.

| Seeder (`database/seeders/`) | Creates |
| --- | --- |
| `DatabaseSeeder` | One example factory user; suppresses model events. Does not call the activity seeder. |
| `ActivityLogSeeder` | 50 registered users, 20 guests, 10 guest activations and 100 synthetic donations, with example-domain addresses and idempotent activity records. |

## Factory states

| Factory (`database/factories/`) | State |
| --- | --- |
| `UserFactory` | Generated names/email, verified timestamp, hashed test password, User role |
| `UserFactory::unverified()` | Clears email verification |
| `UserFactory::admin()` | Admin role |
| `UserFactory::support()` | Support role |
| `DonationFactory` | One-time iDEAL donation with random amount and synthetic Stripe reference |
| `DonationFactory::business()` | Business donor and generated company name |

## Administrator and support accounts

Existing administrators manage roles through `UserDirectory.php` (`changeRole`, `requestAdminPermissions`, `confirmAdminPermissions`). New accounts created there default to User. Authorization lives in `UserPolicy.php`.

There is no dedicated first-administrator provisioning command. Contact the project owner for the initial hosted administrator account. Use factory states only in isolated tests, not to provision hosted accounts.

[Wiki home](https://github.com/toon-van-berkel/WaterDefender/wiki) · [Repository README](https://github.com/toon-van-berkel/WaterDefender#readme)
