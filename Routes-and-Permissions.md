![Routes & Permissions — Application endpoints, roles and ownership checks](assets/banners/routes-and-permissions.png)

[Public/auth](#public-and-authentication-routes) · [Donations](#donation-routes) · [Dashboard](#dashboard-routes) · [Staff](#administration-and-support) · [Framework](#framework-routes)

## Application-defined routes

List runtime routes with `php artisan route:list` (includes package routes). The tables below cover application routes; middleware, policies and component checks also apply.

### Public and authentication routes

| Method | URL                                     | Route name             | Entry point                        | Access                              |
| ------ | --------------------------------------- | ---------------------- | ---------------------------------- | ----------------------------------- |
| GET    | `/`                                     | `home`                 | `ShowLanding`                      | Public                              |
| GET    | `/about`                                | `about`                | `ShowAbout`                        | Public                              |
| GET    | `/faq`                                  | `pages.support.faq`    | `ShowFaq`                          | Public                              |
| GET    | `/privacy-policy`                       | `privacy-policy`       | Information view                   | Public                              |
| GET    | `/donation-terms`                       | `donation-terms`       | Information view                   | Public                              |
| GET    | `/register`                             | `register.show`        | `ShowRegister`                     | Guest                               |
| GET    | `/login`                                | `login.show`           | `ShowLogin`                        | Guest                               |
| GET    | `/forgot-password`                      | `password.request`     | Fortify reset-link controller      | Public                              |
| POST   | `/forgot-password`                      | `password.email`       | Fortify reset-link controller      | Throttled                           |
| GET    | `/reset-password/{token}`               | `password.reset`       | Fortify new-password controller    | Public                              |
| POST   | `/reset-password`                       | `password.update`      | Fortify new-password controller    | Throttled, account-match middleware |
| GET    | `/register/activate/{user}/{emailHash}` | `guest.activate.show`  | `GuestActivationController::show`  | Guest, signed, throttled            |
| POST   | `/register/activate/{user}/{emailHash}` | `guest.activate.store` | `GuestActivationController::store` | Guest, signed, throttled            |
| GET    | `/logout`                               | `logout.show`          | Logout view                        | Authenticated                       |
| POST   | `/logout`                               | `logout`               | Fortify session controller         | Authenticated                       |

Defined in `routes/web.php`, `routes/routes/legal.php` and `routes/routes/auth.php`.

The reset routes use `RoutePath::for`, so the listed paths are the configured fallback paths.

### Donation routes

| Method | URL                             | Route name          | Entry point                 | Access                                            |
| ------ | ------------------------------- | ------------------- | --------------------------- | ------------------------------------------------- |
| GET    | `/donate`                       | `donations.create`  | `CreateDonation`            | Public                                            |
| GET    | `/donate/result`                | `donations.result`  | `DonationResultController`  | Session allowlist, matching user, throttle 30/min |
| GET    | `/donations/{donation}/receipt` | `donations.receipt` | `DonationReceiptController` | Authenticated owner                               |
| POST   | `/stripe/webhook`               | `stripe.webhook`    | `StripeWebhookController`   | Stripe signature verification                     |

Defined in `routes/routes/donation.php`; access checks in `DonationResultController.php` and `DonationPolicy.php`.

### Dashboard routes

| Method | URL                                          | Route name                  | Entry point         | Access                 |
| ------ | -------------------------------------------- | --------------------------- | ------------------- | ---------------------- |
| GET    | `/dashboard`                                 | `dashboard`                 | `ShowDashboard`     | Authenticated          |
| GET    | `/dashboard/profile`                         | `dashboard.profile`         | `ShowProfile`       | Authenticated          |
| GET    | `/dashboard/profile/edit`                    | `dashboard.profile.edit`    | `ShowProfile`       | Authenticated          |
| GET    | `/dashboard/donations`                       | `dashboard.donations`       | `DonationsOverview` | Authenticated          |
| GET    | `/dashboard/donations/{retryDonation}/retry` | `dashboard.donations.retry` | `DonationsOverview` | Owner, retryable state |
| GET    | `/dashboard/donations/{donation}`            | `dashboard.donations.show`  | `ShowDonation`      | Owner                  |
| GET    | `/dashboard/monthly-donations`               | `monthly-donations`         | Information view    | Authenticated          |

Defined in `routes/routes/dashboard.php`; donation ownership in `ShowDonation.php` and `DonationsOverview.php`.

### Administration and support

| Method | URL                                                 | Route name                   | Entry point            | Access                           |
| ------ | --------------------------------------------------- | ---------------------------- | ---------------------- | -------------------------------- |
| GET    | `/dashboard/admin`                                  | `admin.show`                 | `ShowAdmin`            | Admin                            |
| GET    | `/dashboard/admin/activity`                         | `admin.activity`             | `ActivityIndex`        | Admin                            |
| GET    | `/dashboard/admin/users`                            | `admin.users`                | `UserDirectory`        | Admin                            |
| GET    | `/dashboard/admin/supporters/{supporter}/donations` | `admin.supporters.donations` | `ShowSupporterProfile` | Admin                            |
| GET    | `/dashboard/support/inbox`                          | `support.inbox`              | `SupportInbox`         | Support or Admin                 |
| GET    | `/dashboard/support/search`                         | `supporter.search`           | `UserDirectory`        | Support or Admin                 |
| GET    | `/dashboard/support/search/{supporter}`             | `supporter.profile`          | `ShowSupporterProfile` | Support or Admin, subject policy |
| GET    | `/dashboard/support/search/{supporter}/activity`    | `supporter.activity`         | `ShowSupporterProfile` | Support or Admin, subject policy |

Defined in `routes/routes/admin.php` and `routes/routes/support.php`; subject access in `UserPolicy.php`.

Support cannot view administrator donation histories. The activity and admin supporter routes explicitly allow soft-deleted model binding where `withTrashed()` is used.

### Framework routes

Fortify also registers routes for enabled registration, password reset, profile updates, two-factor authentication and passkeys.

Fortify configuration: `config/fortify.php`, `FortifyServiceProvider.php`.

The framework health endpoint is `/up` (`bootstrap/app.php`).

[Wiki home](https://github.com/toon-van-berkel/WaterDefender/wiki) · [Repository README](https://github.com/toon-van-berkel/WaterDefender#readme)
