![Accounts & Seeders — Test data, factories and initial staff provisioning](assets/banners/accounts-and-seeders.png)

## Seed local demo data

> [!WARNING]
> Use only an isolated, disposable database with `APP_ENV=local` or `testing`. The environment guard does not verify database isolation. Never seed a hosted database.

```bash
php artisan db:seed
php artisan db:seed --class=ActivityLogSeeder
```

Run only the seeder you need.

| Seeder (`database/seeders/`) | Creates                                                                                                                                          |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `DatabaseSeeder`             | One example factory user; suppresses model events. Does not call the activity seeder.                                                            |
| `ActivityLogSeeder`          | 50 registered users, 20 guests, 10 guest activations and 100 synthetic donations, with example-domain addresses and idempotent activity records. |

## Factory states

| Factory (`database/factories/`) | State                                                                      |
| ------------------------------- | -------------------------------------------------------------------------- |
| `UserFactory`                   | Generated names/email, verified timestamp, hashed test password, User role |
| `UserFactory::unverified()`     | Clears email verification                                                  |
| `UserFactory::admin()`          | Admin role                                                                 |
| `UserFactory::support()`        | Support role                                                               |
| `DonationFactory`               | One-time iDEAL donation with random amount and synthetic Stripe reference  |
| `DonationFactory::business()`   | Business donor and generated company name                                  |

## Administrator and support accounts

Existing administrators manage roles through `UserDirectory.php` (`changeRole`, `requestAdminPermissions`, `confirmAdminPermissions`). New accounts created there default to User. Authorization lives in `UserPolicy.php`.

No dedicated first-administrator provisioning command is defined. Agree the initial hosted-admin procedure with the project owner. Factory states are for isolated tests only; never use their passwords, identities or synthetic Stripe references on deployed systems.

[Wiki home](https://github.com/toon-van-berkel/WaterDefender/wiki) · [Repository README](https://github.com/toon-van-berkel/WaterDefender#readme)
