![Administration & Activity — Donation statistics, user management and audit events](assets/banners/administration-and-activity.png)

## Dashboard statistics

`ShowAdmin.php` aggregates recorded, non-deleted donations by creation date: total, twelve monthly totals, personal and business totals. Refunds and disputes are not subtracted; these are gross recorded amounts, not net receipts.

## User management

`UserDirectory.php` handles operations; permissions are enforced by `UserPolicy.php`.

| Operation | Authorization and behavior |
|---|---|
| Search | Support/Admin access, name/email search, role filtering |
| Create account | Admin gate, names, email and password validation, default User role |
| Edit names | Admin gate and `manageNames` policy |
| Change role | Admin gate, enum validation, transaction and policy check |
| Grant admin | Separate confirmation path |
| Disable | Prevents self-disable, clears remember token and soft-deletes user |
| Reactivate | Restores soft-deleted user with admin authorization |
| Revoke admin | Separate policy, excludes self and guests |

Disabling an account soft-deletes the user and clears the remember token. It does not cancel the account's Stripe subscriptions.

## Activity logging

`ActivityLogger::log` (in `app/Services/ActivityLogger.php`) stores actor, event, polymorphic subject, optional idempotency key and creation time. With a key, it uses `firstOrCreate`; otherwise it inserts a record.

| Event | Producer |
|---|---|
| `auth.login` | `app/Providers/AppServiceProvider.php` |
| `auth.logout` | `AppServiceProvider.php` |
| `user.created` | `app/Models/User.php` |
| `user.guest_created` | `User.php` |
| `user.activated` | `app/Http/Controllers/GuestActivationController.php`; `UserDirectory.php` |
| `user.profile_updated` | `app/Livewire/Pages/Profile/ShowProfile.php`; `app/Actions/Fortify/UpdateUserProfileInformation.php` |
| `user.role_updated` | `UserDirectory.php` |
| `user.disabled` | `UserDirectory.php` |
| `donation.received` | `app/Actions/Donations/RecordDonation.php` |

`ActivityIndex.php`: search, filter by event, latest first and 25 entries per page. `ActivityPresenter.php`: human-readable descriptions and missing-subject handling.

Activity logs are database records for staff activity history, not an immutable audit trail. Some logging failures are reported without blocking the primary operation; historical subjects may no longer be available.

[Wiki home](https://github.com/toon-van-berkel/WaterDefender/wiki) · [Repository README](https://github.com/toon-van-berkel/WaterDefender#readme)
