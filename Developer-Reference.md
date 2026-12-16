# Developer Reference

This page provides the detailed technical handover for WaterDefender, a fictional educational TLE2 project. For the essential setup, technology stack, ERD and deployment overview, start with the [repository README](https://github.com/toon-van-berkel/WaterDefender#readme). Source-code links below target the stabilization branch (`develop`); confirm the final merged version before submission. Use Stripe sandbox credentials for demonstration and testing.

## Getting Started

### Requirements

- PHP 8.5
- Composer
- Node.js 26.13.1
- npm 12.2.3

Node.js and npm versions are managed through Volta.

#### Optional development tools

- Docker with Docker Compose — local email testing.
- Stripe CLI — local payment and webhook testing.
- Stripe Sandbox account access — payment integration.

### Installation

```bash
git clone https://github.com/toon-van-berkel/WaterDefender.git
cd WaterDefender
touch database/database.sqlite
composer run setup
```

On Windows, use `New-Item -ItemType File database/database.sqlite` instead of `touch` if the file does not exist. The setup script installs dependencies, configures the environment,
generates the application key, runs migrations and builds frontend assets.

Configure Reverb if the required environment variables are missing:

```bash
php artisan reverb:install
```

Ensure `BROADCAST_CONNECTION=reverb` is set once in `.env`. For plain HTTP local development use `VITE_REVERB_HOST=127.0.0.1`, `VITE_REVERB_PORT=8080` and `VITE_REVERB_SCHEME=http`; the example currently includes Herd-oriented public WebSocket settings.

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

Ensure a queue worker is running for queued background jobs
and broadcasts.

Open [localhost:8000](http://localhost:8000) in your browser.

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

Start the following services in separate terminals:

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

After pulling changes, synchronize local dependencies and migrations:

```bash
composer install
npm install
php artisan migrate
php artisan optimize:clear
```

Check `.env.example` for new environment variables and restart
the development services when necessary.

### Local Development Services

Additional services are required when developing or testing
email delivery and payment functionality.

#### Mailpit — Email Testing

Mailpit provides a local SMTP server and web interface for inspecting
outgoing emails without sending them to real recipients.

Ensure Docker is running and start the Mailpit container:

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

#### Stripe — Payment Testing

WaterDefender uses Stripe Elements and Checkout Sessions
to process one-time iDEAL donations and monthly donations with SEPA Direct Debit authorisation.

Install the [Stripe CLI](https://docs.stripe.com/stripe-cli)
and authenticate with the appropriate Stripe Sandbox account:

```bash
stripe login
```

Configure the Stripe credentials in `.env`:

```dotenv
STRIPE_KEY=
STRIPE_SECRET=
STRIPE_WEBHOOK_SECRET=
STRIPE_MONTHLY_DONATION_PRODUCT_ID=
```

Use Sandbox credentials for local development.

Start the Stripe webhook listener in a separate terminal:

```bash
stripe listen --forward-to http://localhost:8000/stripe/webhook --events checkout.session.completed,checkout.session.async_payment_succeeded,checkout.session.async_payment_failed,checkout.session.expired,invoice_payment.paid,invoice.payment_failed,customer.subscription.updated,customer.subscription.deleted,charge.refunded,refund.created,refund.updated,refund.failed,charge.dispute.created,charge.dispute.updated,charge.dispute.closed
```

When using Laravel Herd, use the following command instead:

```bash
stripe listen --forward-to https://waterdefender.test/stripe/webhook --events checkout.session.completed,checkout.session.async_payment_succeeded,checkout.session.async_payment_failed,checkout.session.expired,invoice_payment.paid,invoice.payment_failed,customer.subscription.updated,customer.subscription.deleted,charge.refunded,refund.created,refund.updated,refund.failed,charge.dispute.created,charge.dispute.updated,charge.dispute.closed
```

Copy the webhook signing secret provided by the Stripe CLI
into `STRIPE_WEBHOOK_SECRET` in `.env`.

If the signing secret changes, update the environment configuration
and clear the application cache:

```bash
php artisan optimize:clear
```

Keep the Stripe listener running while testing payments.

> [!IMPORTANT]
> Only use Stripe Sandbox credentials and test payments during
> local development. Never commit API keys or webhook signing secrets.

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

### Quality Control

Every contribution should pass the PHP quality checks and relevant frontend checks. GitHub Actions runs the PHP quality suite on pushes to main/develop and pull requests; the workflow installs dependencies and builds assets using Composer setup.

```bash
composer run test
```

```mermaid
flowchart LR
    A[Source Code] --> B[Laravel Pint]
    B --> C[Larastan]
    C --> D[Pest]
    D --> E[Ready for Review]

    style A fill:#004A73,color:#fff,stroke:#01CBE1
    style B fill:#004A73,color:#fff,stroke:#01CBE1
    style C fill:#004A73,color:#fff,stroke:#01CBE1
    style D fill:#004A73,color:#fff,stroke:#01CBE1
    style E fill:#01CBE1,color:#004A73,stroke:#01CBE1
```

Individual checks can also be executed independently.

```bash
composer run lint:check
composer run types:check
php artisan test
npm run format:check
node --test tests/Unit/*.test.mjs
```

The repository also contains a browser scenario under `tests/Browser/`; browser execution is not part of the inspected CI workflow.

### Code Formatting

WaterDefender uses automated code formatting to maintain a consistent
code style across the application.

| Formatter    | Responsibility           | Command             |
| :----------- | :----------------------- | :------------------ |
| Laravel Pint | PHP code formatting      | `composer run lint` |
| Prettier     | Frontend code formatting | `npm run format`    |

Run both formatters before submitting a pull request:

```bash
composer run lint
npm run format
```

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

### Shared interface components

Prefer the existing Blade components over duplicating markup. Their current implementation and props are the source of truth. This catalog covers the reusable interface building blocks rather than every icon or page-specific partial.

| Component | Purpose and key interface |
| --- | --- |
| [Button](https://github.com/toon-van-berkel/WaterDefender/blob/develop/resources/views/components/button.blade.php) | `<x-button>`; variants `main`, `cta`, `alt`, `ex`, `blank`, `off`, `danger`; sizes `sm`, `md`, `lg`. Supports `href`, `type`, `disabled`, `full-width`, `icon` and `icon-position`. |
| [Popup](https://github.com/toon-van-berkel/WaterDefender/blob/develop/resources/views/components/popup.blade.php) | `<x-popup>` requires `id`, `title`, `close-action`; optional `error` and `return-focus`. Uses a modal dialog, slot, and restores focus on teardown. |
| [Action menu](https://github.com/toon-van-berkel/WaterDefender/blob/develop/resources/views/components/action-menu.blade.php) | `<x-action-menu>` receives `id` and optional `label`; provide actions in its slot. |
| [Dropdown](https://github.com/toon-van-berkel/WaterDefender/blob/develop/resources/views/components/dropdown.blade.php) | `<x-dropdown>` takes `name`, `label`, `options`, optional `placeholder`, `disabled`; selection updates the named Livewire property. |
| [Tooltip](https://github.com/toon-van-berkel/WaterDefender/blob/develop/resources/views/components/tooltip.blade.php) | `<x-tooltip>` takes `id` and `text`; supply its target in the slot and associate it with the tooltip when appropriate. |
| [Icon](https://github.com/toon-van-berkel/WaterDefender/blob/develop/resources/views/components/icon.blade.php) | `<x-icon>` takes `name`, optional `size` and `color`; it renders an existing SVG component. Provide a meaningful label on icon-only controls. |
| [Input field](https://github.com/toon-van-berkel/WaterDefender/blob/develop/resources/views/components/forms/input-field.blade.php) | `<x-forms.input-field>` takes `name`, `label`, optional `type`, `required`, `requirements`; includes password visibility handling. |
| [Amount input](https://github.com/toon-van-berkel/WaterDefender/blob/develop/resources/views/components/forms/amount-input.blade.php) | `<x-forms.amount-input>` provides a labelled numeric input with `id`, `label`, optional `step`, currency slot and supplementary content. |
| [Segmented control](https://github.com/toon-van-berkel/WaterDefender/blob/develop/resources/views/components/forms/segmented-control.blade.php) | `<x-forms.segmented-control>` receives `name`, `options`, optional `legend` and disabled option values; forwards Livewire model binding to radio inputs. |
| [Collapsible section](https://github.com/toon-van-berkel/WaterDefender/blob/develop/resources/views/components/forms/collapsible-section.blade.php) | `<x-forms.collapsible-section>` takes `title`, optional `expanded` and `native`; renders a native details element or controlled disclosure. |
| [Multi-step](https://github.com/toon-van-berkel/WaterDefender/blob/develop/resources/views/components/forms/multi-step.blade.php) / [Step progress](https://github.com/toon-van-berkel/WaterDefender/blob/develop/resources/views/components/forms/step-progress.blade.php) | Wrap the multi-step form with `<x-forms.multi-step>` and present its progress through `<x-forms.step-progress>` with `steps`, `current` and optional `labels`. |
| [Pagination](https://github.com/toon-van-berkel/WaterDefender/blob/develop/resources/views/components/pagination.blade.php) | `<x-pagination>` takes a paginator, optional result/navigation labels and scrolling targets. |
| [SEPA authorisation](https://github.com/toon-van-berkel/WaterDefender/blob/develop/resources/views/components/sepa-authorisation.blade.php) | `<x-sepa-authorisation>` takes `consent-model`, optional `amount`, `label` and `disclosure-label`; server-side consent validation remains mandatory. |
| [Editorial card](https://github.com/toon-van-berkel/WaterDefender/blob/develop/resources/views/components/editorial-card.blade.php) | Reusable linked news/project card with image, alternate text, title and action. |
| [Site hero](https://github.com/toon-van-berkel/WaterDefender/blob/develop/resources/views/components/site-hero.blade.php) | Reusable public page hero with background and title, optional description, eyebrow and action slots. |
| [Feature row](https://github.com/toon-van-berkel/WaterDefender/blob/develop/resources/views/components/feature-row.blade.php) | Reusable image/content row using label, title, visual slot and optional reverse layout. |
| [Image gallery](https://github.com/toon-van-berkel/WaterDefender/blob/develop/resources/views/components/image-gallery.blade.php) / [Wave split](https://github.com/toon-van-berkel/WaterDefender/blob/develop/resources/views/components/layouts/wave-split.blade.php) | Reusable photographic layouts with clipped images and configurable placement. |
| [Statistics list](https://github.com/toon-van-berkel/WaterDefender/blob/develop/resources/views/components/statistics-list.blade.php) | Present value/label pairs consistently. |
| [FAQ item](https://github.com/toon-van-berkel/WaterDefender/blob/develop/resources/views/components/support/faq-item.blade.php) | Native question-and-answer disclosure with a content slot. |

#### Feature-specific components

- [Layout](https://github.com/toon-van-berkel/WaterDefender/tree/develop/resources/views/components/layout): navbar, public navigation links, footer, breadcrumbs, dashboard sidebar/navigation, support chat and decorative section layout.
- [Donations](https://github.com/toon-van-berkel/WaterDefender/tree/develop/resources/views/components/donations): active monthly donations, history, dashboard header and PDF receipt download.
- [Playground](https://github.com/toon-van-berkel/WaterDefender/blob/develop/resources/views/components/playground.blade.php) and [object information](https://github.com/toon-van-berkel/WaterDefender/blob/develop/resources/views/components/playground-information.blade.php): donor impact visualization and accessible object details.
- [Authentication overlay](https://github.com/toon-van-berkel/WaterDefender/blob/develop/resources/views/components/auth/success-overlay.blade.php): transition following supported authentication events.
- [Supporter details](https://github.com/toon-van-berkel/WaterDefender/blob/develop/resources/views/components/supporter/details.blade.php): staff-facing supporter information.
- [SVG assets](https://github.com/toon-van-berkel/WaterDefender/tree/develop/resources/views/components/svg): project icon implementations; use `<x-icon>` where appropriate.

Component catalog verified against the `develop` branch. Recheck props when changing a component and update related tests and this page.

### Payment details

The dashboard reuses the [Stripe payment step](https://github.com/toon-van-berkel/WaterDefender/blob/develop/resources/views/pages/donations/partials/stripe-payment.blade.php)
and Checkout Elements in setup mode for SEPA mandates. The
[recurring donation service](https://github.com/toon-van-berkel/WaterDefender/blob/develop/app/Services/StripeRecurringDonationService.php)
verifies the completed setup and updates only the matching subscription.
The signed `checkout.session.completed` webhook and the return page share
this verification. A newer setup supersedes older ones, and the previous
payment method stays in place until verification succeeds.

### Monthly donation product

Set `STRIPE_MONTHLY_DONATION_PRODUCT_ID` to the ID of an active, permanent
Stripe product in each environment. Keep it active while subscriptions reference
it. Checkout and amount changes create monthly EUR prices under this product.
Amount changes disable prorations and retain the billing schedule. Existing
subscriptions switch to the permanent product on their next amount change.

## Application Architecture

The application uses server-rendered Blade templates, Livewire components and Laravel services rather than a separate public REST API. Public pages, the donor dashboard and staff dashboards share the same application. Stripe handles payment collection; Reverb and Echo support real-time chat; mail delivery uses Laravel Mail.

| Area | Entry points and implementation |
| --- | --- |
| Authentication | [Fortify actions](https://github.com/toon-van-berkel/WaterDefender/tree/develop/app/Actions/Fortify), [auth routes](https://github.com/toon-van-berkel/WaterDefender/blob/develop/routes/routes/auth.php), user model and profile Livewire pages |
| Donation checkout | [CreateDonation](https://github.com/toon-van-berkel/WaterDefender/blob/develop/app/Livewire/Pages/Donate/CreateDonation.php), [DonationCheckoutService](https://github.com/toon-van-berkel/WaterDefender/blob/develop/app/Services/Donations/DonationCheckoutService.php), [DonationDraftService](https://github.com/toon-van-berkel/WaterDefender/blob/develop/app/Services/Donations/DonationDraftService.php) |
| Payment processing | [StripeWebhookController](https://github.com/toon-van-berkel/WaterDefender/blob/develop/app/Http/Controllers/StripeWebhookController.php), [DonationResultController](https://github.com/toon-van-berkel/WaterDefender/blob/develop/app/Http/Controllers/DonationResultController.php), [StripeDonationService](https://github.com/toon-van-berkel/WaterDefender/blob/develop/app/Services/StripeDonationService.php), [StripeRecurringDonationService](https://github.com/toon-van-berkel/WaterDefender/blob/develop/app/Services/StripeRecurringDonationService.php) |
| Persistence | [RecordDonation](https://github.com/toon-van-berkel/WaterDefender/blob/develop/app/Actions/Donations/RecordDonation.php), [models](https://github.com/toon-van-berkel/WaterDefender/tree/develop/app/Models), [migrations](https://github.com/toon-van-berkel/WaterDefender/tree/develop/database/migrations) |
| Donor dashboard | [DonationsOverview](https://github.com/toon-van-berkel/WaterDefender/blob/develop/app/Livewire/Pages/Donate/DonationsOverview.php), [ShowDonation](https://github.com/toon-van-berkel/WaterDefender/blob/develop/app/Livewire/Pages/Donate/ShowDonation.php), [DonationReceiptController](https://github.com/toon-van-berkel/WaterDefender/blob/develop/app/Http/Controllers/DonationReceiptController.php) |
| Mail | [DonationNotificationService](https://github.com/toon-van-berkel/WaterDefender/blob/develop/app/Services/DonationNotificationService.php), [EmailDeliveryService](https://github.com/toon-van-berkel/WaterDefender/blob/develop/app/Services/EmailDeliveryService.php), [mailables](https://github.com/toon-van-berkel/WaterDefender/tree/develop/app/Mail) |
| Support and administration | [support routes](https://github.com/toon-van-berkel/WaterDefender/blob/develop/routes/routes/support.php), [admin routes](https://github.com/toon-van-berkel/WaterDefender/blob/develop/routes/routes/admin.php), [broadcast channels](https://github.com/toon-van-berkel/WaterDefender/blob/develop/routes/channels.php), [SupportInbox](https://github.com/toon-van-berkel/WaterDefender/blob/develop/app/Livewire/Pages/Support/SupportInbox.php), [SupportChat](https://github.com/toon-van-berkel/WaterDefender/blob/develop/app/Livewire/Components/Layout/SupportChat.php) |
| Authorization | [policies](https://github.com/toon-van-berkel/WaterDefender/tree/develop/app/Policies), [role middleware](https://github.com/toon-van-berkel/WaterDefender/blob/develop/app/Http/Middleware/CheckRole.php), [ProtectsAuthenticatedState](https://github.com/toon-van-berkel/WaterDefender/blob/develop/app/Livewire/Concerns/ProtectsAuthenticatedState.php) |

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

Public users can browse and donate. Registered users have a personal dashboard and donation history. Support users can access support workflows; administrators have administration and activity views. Staff permissions are hierarchical, but personal donation views remain owner-scoped even for staff. Policies and server-side checks enforce access, not merely navigation visibility. Protected Livewire components also bind state to an authenticated account and session.

## Database & ERD

The schema uses SQLite and Laravel migrations as the source of truth. The diagrams below were cross-checked against an exported local SQLite schema from the stabilization phase: 18 application/framework tables, 182 columns and 13 database-enforced foreign keys (excluding SQLite's internal sequence table). The diagrams show the keys and principal business fields; migrations define the complete column list, defaults, indexes and nullability.

### Donations and payments

```mermaid
erDiagram
USERS |o--o{ RECURRING_DONATIONS : owns
    USERS |o--o{ DONATIONS : makes
    RECURRING_DONATIONS |o--o{ DONATIONS : generates
    USERS |o--o{ PENDING_CHECKOUTS : starts
    RECURRING_DONATIONS |o--o{ PENDING_CHECKOUTS : tracks
    DONATIONS |o--o{ DONATION_ADJUSTMENTS : has
    USERS |o--o{ EMAIL_LOGS : receives
    DONATIONS |o--o{ EMAIL_LOGS : generates
    RECURRING_DONATIONS |o--o{ EMAIL_LOGS : generates
    USERS {
        INTEGER id PK
        varchar email UK
        INTEGER roles
        boolean is_guest
        datetime deleted_at
    }
    RECURRING_DONATIONS {
        INTEGER id PK
        INTEGER user_id FK
        numeric amount
        varchar status
        varchar stripe_customer_id
        varchar stripe_subscription_id UK
        varchar stripe_checkout_session_id UK
        datetime paused_at
        datetime canceled_at
        datetime deleted_at
    }
    DONATIONS {
        INTEGER id PK
        INTEGER user_id FK
        INTEGER recurring_donation_id FK
        numeric amount
        varchar type
        varchar payment_method
        varchar stripe_checkout_session_id UK
        varchar stripe_payment_intent_id UK
        varchar stripe_invoice_payment_id UK
        varchar stripe_invoice_id
        varchar donor_email
        datetime confirmation_sent_at
        datetime activation_sent_at
        datetime deleted_at
    }
    PENDING_CHECKOUTS {
        varchar id PK
        INTEGER user_id FK
        INTEGER recurring_donation_id FK
        INTEGER amount_in_cents
        varchar currency
        varchar frequency
        varchar status
        boolean create_account
        TEXT snapshot
        varchar checkout_scope UK
        varchar stripe_checkout_session_id UK
        datetime monthly_consented_at
        varchar monthly_consent_version
        datetime completed_at
        datetime snapshot_purged_at
    }
    DONATION_ADJUSTMENTS {
        INTEGER id PK
        INTEGER donation_id FK
        varchar stripe_object_id UK
        varchar type
        varchar status
        INTEGER amount
        varchar currency
    }
    EMAIL_LOGS {
        INTEGER id PK
        INTEGER user_id FK
        INTEGER donation_id FK
        INTEGER recurring_donation_id FK
        varchar recipient
        varchar type
        varchar status
        varchar idempotency_key UK
        INTEGER attempts
        datetime sent_at
    }
```

- `donations` represents individual recorded payments. `recurring_donations` represents monthly agreements, not individual invoices. Their numeric IDs belong to separate namespaces.
- `pending_checkouts` holds encrypted donor snapshots and a UUID, along with payment scope, amount in cents, status and monthly consent. Its Stripe Checkout Session reference correlates events with subsequent payment records; it is not a foreign key to `donations`. A recurring donation can have several checkout records at the database level; the model exposes the latest checkout.
- `donations.amount` and `recurring_donations.amount` are decimal EUR amounts; `pending_checkouts.amount_in_cents` and `donation_adjustments.amount` are integer minor units. Keep conversions explicit.
- Nullable Stripe payment identifiers and idempotency keys have unique indexes where shown. Stripe invoice IDs and customer IDs are indexed but not unique.
- Donation records retain the submitted donor and billing details separately from editable account profiles. Refunds and disputes are recorded as adjustments rather than overwriting the original payment.

### Accounts, support and audit

```mermaid
erDiagram
USERS ||--o{ PASSKEYS : registers
    USERS |o--o{ SUPPORT_CONVERSATIONS : assigned
    USERS |o--o{ MESSAGES : sends
    USERS |o--o{ ACTIVITY_LOGS : performs
    SUPPORT_CONVERSATIONS |o..o{ MESSAGES : groups_by_uuid
    USERS {
        INTEGER id PK
        varchar name
        varchar email UK
        varchar password
        INTEGER roles
        boolean is_guest
        varchar guest_activation_token_hash
        datetime deleted_at
    }
    PASSKEYS {
        INTEGER id PK
        INTEGER user_id FK
        varchar name
        varchar credential_id UK
        TEXT credential
        datetime last_used_at
    }
    SUPPORT_CONVERSATIONS {
        varchar chat_uuid PK
        varchar sender_name
        varchar status
        INTEGER assigned_to FK
        INTEGER unread_count
        datetime last_message_at
    }
    MESSAGES {
        INTEGER id PK
        varchar chat_uuid
        INTEGER user_id FK
        varchar sender_name
        TEXT body
        boolean is_staff
        datetime created_at
    }
    ACTIVITY_LOGS {
        INTEGER id PK
        INTEGER user_id FK
        varchar event
        varchar subject_type
        INTEGER subject_id
        varchar idempotency_key UK
        datetime created_at
    }
```

All solid links in these diagrams represent actual SQLite foreign keys. The dashed conversation link is an application-level association through `chat_uuid`, not a database constraint. The `activity_logs.subject_type` and `subject_id` pair is a nullable polymorphic Eloquent reference (for example to a donation or user), not a foreign key. A separate nullable `user_id` identifies the actor.

Passkeys cascade on physical user deletion. The other 12 foreign keys use `ON DELETE SET NULL`, preserving historical records; users, donations and recurring donations also support soft deletion. The user role is an integer: 0 = user, 1 = support, 2 = admin.

### Framework tables

| Table | Purpose |
| --- | --- |
| `migrations` | Applied migration history |
| `password_reset_tokens` | Password reset tokens keyed by email |
| `sessions` | Session payload and optional indexed user ID (no database FK) |
| `cache`, `cache_locks` | Shared database cache and locks |
| `jobs`, `job_batches`, `failed_jobs` | Queue storage and failure tracking |

When changing the schema, create a new migration and update the models, factories, tests and ERD together. Do not edit historical migrations that have already run in shared environments.

## Configuration

Environment-specific configuration is managed through `.env`.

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

## Deployment

### Environment layout

The current hosting setup uses an Ubuntu 26.04 LTS x86-64 server running Nginx, PHP 8.5-FPM, SQLite and two independent Laravel installations. PHP 8.5.4, Composer 2.9.5, Nginx 1.28.3, Node 26.14.0 and npm 11.21.3 were observed on the server. Use the repository's Volta pins for reproducible local frontend development; CI currently uses PHP 8.4 and Node 22, so the version matrix is not identical.

| Environment | Branch | External endpoint | Internal Reverb port |
| --- | --- | --- | --- |
| Development | `develop` | [dev.waterdefender.eu](https://dev.waterdefender.eu) | 8081 |
| Production | `main` | [waterdefender.eu](https://waterdefender.eu) | 8080 |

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
6. Configure separate Stripe credentials, permanent monthly product ID and webhook signing secret for each environment. Register `https://<environment-domain>/stripe/webhook` with the events listed under Stripe payment testing. Use sandbox credentials for both public demonstration and development environments. Configure SMTP for permitted delivery and rebuild Vite assets after any public Reverb or Stripe configuration changes.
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

The database queue requires a continuously supervised `php artisan queue:work` process if asynchronous jobs are dispatched. Configure a separate Laravel scheduler invocation for each environment, for example a cron entry running the following as the deployment user every minute:

```cron
* * * * * cd /path/to/application && /usr/bin/php artisan schedule:run >> /dev/null 2>&1
```

The application schedules `donations:cleanup-checkouts` daily at 03:00 UTC. It verifies abandoned Stripe sessions before removing unnecessary donor snapshots. To inspect eligibility without purging data:

```bash
php artisan donations:cleanup-checkouts --dry-run
php artisan schedule:list
```

The observed infrastructure already runs Reverb and the SMTP service; a persistent queue worker and Laravel scheduler were not confirmed. These are operational setup requirements, not claims that those processes are already installed.

### Updating an existing deployment

The current server-side update script targets either environment, pulls changes (including a hard reset of tracked files), installs Composer and npm dependencies, builds Vite+ assets, runs database migrations and reapplies file permissions. Development has a five-minute polling cron job and the repository also defines a CI-success SSH deployment workflow for `develop`. Production has a separate script target; an automatic production trigger was not confirmed.

For a safer controlled update, run the following from the correct checkout as the deployment user, after validating CI and taking a consistent database backup. This is a recommended procedure, not a verbatim copy of the running script:

```bash
git pull --ff-only
composer install --no-interaction --prefer-dist --optimize-autoloader
npm ci
npm run build
php artisan migrate --force
php artisan optimize:clear
php artisan queue:restart
```

Restart the appropriate Reverb service after deploying changes; restart other long-running application services as needed. Verify `php artisan migrate:status`, the `/up` health endpoint, login, a sandbox donation on development, email delivery and WebSocket connections. Keep each environment's database, key and credentials intact. Rollback must account for database compatibility; restoring SQLite requires a consistent backup and an agreed recovery window. Never blindly reset or overwrite persisted data.

## Edge Cases & Error Handling

These scenarios are supported by the implementation and regression tests in the stabilization branch. The linked tests are evidence of intended coverage; this documentation review did not execute the test suite.

| Scenario | Handling | Relevant test |
| --- | --- | --- |
| Repeated checkout submission | Reuses the existing Stripe session for unchanged input; serializes creation by checkout scope and expires an old eligible session before replacement. If payment has started or status cannot be verified, replacement is blocked. | [DonationCheckoutReuseTest](https://github.com/toon-van-berkel/WaterDefender/blob/develop/tests/Feature/Donations/Checkout/DonationCheckoutReuseTest.php) |
| Pending, failed or cancelled payment | A paid record is not created until Stripe confirms payment. A bank authentication in progress can be resumed rather than starting a second payment. A verified paid checkout is not downgraded by a late unpaid event. | [DonationResultTest](https://github.com/toon-van-berkel/WaterDefender/blob/develop/tests/Feature/Donations/Checkout/DonationResultTest.php), [StripeCheckoutStatusTest](https://github.com/toon-van-berkel/WaterDefender/blob/develop/tests/Feature/Donations/Checkout/StripeCheckoutStatusTest.php) |
| Duplicate webhook or inconsistent payment | Verifies the signed payload and provider state; checks checkout identity, currency and amount. Unique provider references and transactional persistence prevent duplicate records. | [GuestDonationTest](https://github.com/toon-van-berkel/WaterDefender/blob/develop/tests/Feature/Donations/Guest/GuestDonationTest.php), [DonationLoggingTest](https://github.com/toon-van-berkel/WaterDefender/blob/develop/tests/Feature/Activity/DonationLoggingTest.php) |
| Guest using a registered email | Does not link a guest donation to an existing registered account solely by email or restore a disabled account. Eligible guests may activate a provisional account and retain its donation history. | [GuestDonationTest](https://github.com/toon-van-berkel/WaterDefender/blob/develop/tests/Feature/Donations/Guest/GuestDonationTest.php) |
| Guest activation links and profile import | Signed link expires after 30 minutes and is bound to the current email and a stored token hash. Reissued links supersede older tokens. Eligible donor information can be imported only after explicit review and consent. | [GuestActivationPageTest](https://github.com/toon-van-berkel/WaterDefender/blob/develop/tests/Feature/GuestActivationPageTest.php), [GuestProfileImportTest](https://github.com/toon-van-berkel/WaterDefender/blob/develop/tests/Feature/Donations/Guest/GuestProfileImportTest.php), [GuestRegistrationRecoveryTest](https://github.com/toon-van-berkel/WaterDefender/blob/develop/tests/Feature/GuestRegistrationRecoveryTest.php) |
| Abandoned donation forms | Drafts expire after 30 minutes of inactivity. Seven-day-old abandoned pending checkout snapshots are purged only after Stripe confirms a terminal unpaid state; failed verification or unresolved payments are retained. Completing an earlier checkout does not discard a newer draft. | [DonationDraftRetentionTest](https://github.com/toon-van-berkel/WaterDefender/blob/develop/tests/Feature/Donations/Checkout/DonationDraftRetentionTest.php), [ExpiredCheckoutCleanupTest](https://github.com/toon-van-berkel/WaterDefender/blob/develop/tests/Feature/Donations/Checkout/ExpiredCheckoutCleanupTest.php) |
| Monthly checkout without mandate consent | Checkout and eligible retries require direct debit authorization; incomplete checkouts can resume where permitted. Expired monthly checkouts are treated as historical. | [DonationDonorDetailsTest](https://github.com/toon-van-berkel/WaterDefender/blob/develop/tests/Feature/Donations/Donor/DonationDonorDetailsTest.php), [MonthlyCheckoutRetryTest](https://github.com/toon-van-berkel/WaterDefender/blob/develop/tests/Feature/Donations/Monthly/MonthlyCheckoutRetryTest.php) |
| Subscription changes or failed payments | Separate amount and payment-detail changes; amount changes retain billing schedule without prorations. A new SEPA setup supersedes older setups and leaves the existing payment method until verification succeeds. Historical subscriptions cannot be resumed. Invoice failures synchronize state and trigger notices. | [MonthlyDonationManagementTest](https://github.com/toon-van-berkel/WaterDefender/blob/develop/tests/Feature/Donations/Monthly/MonthlyDonationManagementTest.php), [MonthlyCheckoutRetryTest](https://github.com/toon-van-berkel/WaterDefender/blob/develop/tests/Feature/Donations/Monthly/MonthlyCheckoutRetryTest.php) |
| Changing personal or billing details | Initial monthly payment keeps the submitted snapshot; later monthly payments use updated profile details where applicable. Profile changes require explicit consent during donation and do not rewrite previous receipts. | [RecurringSnapshotTest](https://github.com/toon-van-berkel/WaterDefender/blob/develop/tests/Feature/Donations/Monthly/RecurringSnapshotTest.php), [DonationAddressTest](https://github.com/toon-van-berkel/WaterDefender/blob/develop/tests/Feature/Donations/Donor/DonationAddressTest.php) |
| Refunds and disputes | Separate adjustment records preserve the original donation while deriving paid, partially refunded, refunded and dispute statuses. | [Donation model](https://github.com/toon-van-berkel/WaterDefender/blob/develop/app/Models/Donation.php), [DonationEmailTest](https://github.com/toon-van-berkel/WaterDefender/blob/develop/tests/Feature/Donations/DonationEmailTest.php) |
| Email sending failure | Logs pending, sent or failed status and attempts, with cache locks and idempotency keys. A failed send is not shown as a successful confirmation; application retries may attempt a failed delivery again. | [EmailDeliveryService](https://github.com/toon-van-berkel/WaterDefender/blob/develop/app/Services/EmailDeliveryService.php), [DonationResultTest](https://github.com/toon-van-berkel/WaterDefender/blob/develop/tests/Feature/Donations/Checkout/DonationResultTest.php) |
| Unauthorized donation access or overlapping IDs | Individual donation details and monthly management resolve distinct models and enforce ownership. Personal overview state remains scoped even for staff. | [DonationDetailsTest](https://github.com/toon-van-berkel/WaterDefender/blob/develop/tests/Feature/Donations/DonationDetailsTest.php), [AuthorizationPolicyTest](https://github.com/toon-van-berkel/WaterDefender/blob/develop/tests/Feature/AuthorizationPolicyTest.php) |
| Account switching, logout or staff role removal | Protected Livewire hydration checks owner/session fingerprint and reevaluates required authorization, rejecting old or unauthorized state. | [LivewireAuthorizationTest](https://github.com/toon-van-berkel/WaterDefender/blob/develop/tests/Feature/Auth/LivewireAuthorizationTest.php) |
| Email address changes | Equivalent normalized addresses do not trigger unnecessary password prompts; actual address changes require the current password and compare with persisted state. | [ProfileEditingTest](https://github.com/toon-van-berkel/WaterDefender/blob/develop/tests/Feature/Profile/ProfileEditingTest.php) |

### Security and operational boundaries

- Never trust frontend totals, role values, or a redirect as evidence of a verified payment or authorization. Validate input and authorizations at the server boundary.
- The Stripe webhook is exempt from browser CSRF protection because it authenticates the original payload using a signed Stripe header. Keep the signing secret environment-specific.
- Receipt downloads are owner-authorized and use a private, no-store response. Avoid logging donor snapshots, tokens or secrets.
- Use only sandbox payments in this educational project, including its hosted demonstration. Do not send real customer mail from a local environment.
- Unique database keys and transactions protect application records; external mail delivery and provider/network failures still require monitoring and reconciliation.

## Maintenance & Future Development

The project is in final stabilization; remaining wording and editorial changes need not alter this architecture. Before handing over the final release, verify this README against the merged branch and rerun the documented checks.

| Improvement | Recommended next step |
| --- | --- |
| Production operations | Supervise per-environment queue workers and the scheduler, maintain security updates, renew TLS, and monitor failures. |
| Deployment reliability | Consolidate duplicate development deployment triggers, pin build/runtime versions consistently, make deployments fail-fast, and add explicit health checks and database backups before migration. |
| Data maintenance | Test restoration procedures and ensure retention cleanup executes on schedule. Review privacy and retention requirements for snapshots, receipts and audit logs. |
| Payment and mail reliability | Add monitoring and reconciliation for failed webhooks, subscription events and mail delivery; keep Stripe test fixtures aligned with external API changes. |
| Test coverage | Extend end-to-end testing across browser viewports and supported payment scenarios. Keep permission and ownership regression tests when adding roles or staff features. |
| Documentation | Update migration diagrams, service maps, configuration examples and tests with each material technical change. |

## Contributing

1. Create a feature or fix branch.
2. Follow the existing Laravel and frontend conventions.
3. Add or update relevant tests.
4. Format PHP code using `composer run lint`.
5. Format frontend code using `npm run format`.
6. Run `composer run test`.
7. Submit a pull request.

