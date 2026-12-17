![Application Architecture — Laravel services, components and donation workflows](assets/banners/workflow.png)

[Structure](#project-structure) · [Architecture](#application-architecture) · [Donation flow](#donation-lifecycle) · [Roles](#authentication-and-roles) · [Monthly donations](#monthly-donation-management)

## Project Structure

```text
WaterDefender/
├── app/                 # Application logic
├── bootstrap/           # Framework initialization
├── config/              # Application configuration
├── database/
│   ├── factories/
│   ├── migrations/
│   └── seeders/
├── public/              # Public assets
├── resources/
│   ├── css/             # SCSS and CSS stylesheets
│   ├── js/              # JavaScript
│   └── views/           # Blade and Livewire views
├── routes/              # Application routes
├── tests/
│   ├── Feature/
│   └── Unit/
├── .env.example
├── composer.json
└── package.json
```

See [UI Components](https://github.com/toon-van-berkel/WaterDefender/wiki/UI-Components).

## Application Architecture

The application uses server-rendered Blade templates, Livewire components and Laravel services rather than a separate public REST API. Public pages, the donor dashboard and staff dashboards share the same application. Stripe handles payment collection; Reverb and Echo support real-time chat; mail delivery uses synchronous Laravel Mail. The delivery service logs attempts and statuses, with idempotency keys and cache locks. A sent log records acceptance by the configured transport, not delivery to an inbox. Chat-message events implement `ShouldBroadcastNow`.

| Area                       | Entry points and implementation                                                                                                  |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Authentication             | `app/Actions/Fortify`, `auth.php`, user model and profile Livewire pages                                                         |
| Donation checkout          | `CreateDonation.php`, `DonationCheckoutService.php`, `DonationDraftService.php`                                                  |
| Payment processing         | `StripeWebhookController.php`, `DonationResultController.php`, `StripeDonationService.php`, `StripeRecurringDonationService.php` |
| Persistence                | `RecordDonation.php`, `app/Models`, `database/migrations`                                                                        |
| Donor dashboard            | `DonationsOverview.php`, `ShowDonation.php`, `DonationReceiptController.php`                                                     |
| Mail                       | `DonationNotificationService.php`, `EmailDeliveryService.php`, `app/Mail`                                                        |
| Support and administration | `support.php`, `admin.php`, `channels.php`, `SupportInbox.php`, `SupportChat.php`                                                |
| Authorization              | `app/Policies`, `CheckRole.php`, `ProtectsAuthenticatedState.php`                                                                |

### Donation lifecycle

```mermaid
flowchart TD
    A[Donor completes amount and donor details] --> B[CreateDonation]
    B --> C[DonationCheckoutService]
    C --> D[(Pending checkout UUID and encrypted snapshot)]
    C --> E[Stripe Checkout and Elements]
    E --> F[Bank authorization or SEPA mandate]
    F --> G[Signed Stripe webhook]
    F --> H[Donation result page]
    G --> I{Event or checkout type}
    H --> J[Retrieve and verify Stripe state]
    J --> I
    I -->|One-time payment| K[StripeDonationService and StripePaymentService]
    I -->|Monthly agreement or invoice| L[StripeRecurringDonationService]
    I -->|Unpaid or expired| M[StripeCheckoutStatusService]
    K --> N[RecordDonation transaction]
    L --> O[Subscription synchronization and verified invoice recording]
    N --> P[(Donation and activity log)]
    O --> P
    N --> Q[DonationNotificationService after commit]
    O --> Q
    Q --> R[EmailDeliveryService and email logs]
    Q --> S[GuestActivationService if eligible]
    P --> T[Donor dashboard and PDF receipt]
    S --> U[Signed guest activation route]
```

The browser's return URL is not proof of payment. Stripe resources are retrieved and checked against the locally stored checkout reference, currency, amount and appropriate payment state. One-time payments use iDEAL. Monthly agreements require SEPA Direct Debit authorization; verified monthly invoice payments may use iDEAL or SEPA Direct Debit. A monthly setup or incomplete subscription is not itself a paid donation. Invoice payment events create the corresponding individual donation records when verified. Refund and dispute events synchronize separate adjustment records.

The result page supports recovery and only displays results the current account or authorized browser session may access. The webhook endpoint independently verifies Stripe's signature before dispatching events. Transactional recording and unique provider identifiers limit duplicate persistence; notification delivery uses application-level idempotency and is not an absolute guarantee of exactly-once external delivery.

### Authentication and roles

Public users can browse and donate. Initial registration accepts email and password; first and last names are nullable. Guest activation requires first and last names. Fortify enables two-factor authentication and passkeys. Registered users have a personal dashboard and donation history. Support users can access support workflows; administrators have administration and activity views. Staff permissions are hierarchical, but personal donation views remain owner-scoped even for staff. Policies and server-side checks enforce access, not merely navigation visibility. Role values are User 0, Support 1 and Admin 2; higher roles inherit route access where role middleware is used. Protected Livewire components also bind state to an authenticated account and session.

### Monthly donation management

| Operation              | Implementation                                                                                                                              |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| Change amount          | Update the subscription item with a dynamically created monthly price, using no proration; update the local amount and send a notification. |
| Pause                  | Set Stripe pause collection behavior to `void` and record the pause locally.                                                                |
| Resume                 | Resume a paused subscription or remove pause collection; the explicit resume path preserves the billing anchor.                             |
| Cancel                 | Cancel with `invoice_now=false` and `prorate=false`, then record cancellation locally.                                                      |
| Update payment details | Verify a matching succeeded setup intent, SEPA payment method and active multi-use mandate before changing the default method.              |

Monthly donation operations live in `StripeRecurringDonationService.php`.

### Payment details

The dashboard reuses the `stripe-payment.blade.php`
and Checkout Elements in setup mode for SEPA mandates. The
`StripeRecurringDonationService.php`
verifies the completed setup and updates only the matching subscription.
The signed `checkout.session.completed` webhook and the return page share
this verification. A newer setup supersedes older ones, and the previous
payment method stays in place until verification succeeds.

### Monthly donation product

Set `STRIPE_MONTHLY_DONATION_PRODUCT_ID` to the ID of an active, permanent
Stripe product in each environment. Keep it active while subscriptions reference
it. Checkout and amount changes create monthly EUR prices under this product.
Amount changes send `proration_behavior=none` and do not request a new billing anchor. Changed amounts create prices under the configured product; a save with an unchanged amount returns without changing the subscription.

For the required provider settings, see [Stripe Configuration](https://github.com/toon-van-berkel/WaterDefender/wiki/Stripe-Configuration).

## Feature-specific references

- [Interactive Playground](https://github.com/toon-van-berkel/WaterDefender/wiki/Interactive-Playground) — illustrative impact calculations, sprites, grouping and physics.
- [Routes & Permissions](https://github.com/toon-van-berkel/WaterDefender/wiki/Routes-and-Permissions) — endpoints and access boundaries.
- [Support & Real-time Chat](https://github.com/toon-van-berkel/WaterDefender/wiki/Support-and-Realtime) — chat lifecycle and staff inbox.
- [Administration & Activity](https://github.com/toon-van-berkel/WaterDefender/wiki/Administration-and-Activity) — staff operations and recorded donation totals.

[Wiki home](https://github.com/toon-van-berkel/WaterDefender/wiki) · [Repository README](https://github.com/toon-van-berkel/WaterDefender#readme)
