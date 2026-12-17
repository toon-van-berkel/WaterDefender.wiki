![Database & ERD — Entity relationships, schema and migration conventions](assets/banners/database.png)

## Database & ERD

SQLite schema: 18 application/framework tables, 182 columns and 13 enforced foreign keys in the exported stabilization schema (excluding SQLite internals). The diagrams show keys and principal fields; `database/migrations/` defines the complete schema.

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

| Table                                | Purpose                                                       |
| ------------------------------------ | ------------------------------------------------------------- |
| `migrations`                         | Applied migration history                                     |
| `password_reset_tokens`              | Password reset tokens keyed by email                          |
| `sessions`                           | Session payload and optional indexed user ID (no database FK) |
| `cache`, `cache_locks`               | Shared database cache and locks                               |
| `jobs`, `job_batches`, `failed_jobs` | Queue storage and failure tracking                            |

When changing the schema, create a new migration and update the models, factories, tests and ERD together. Do not edit historical migrations that have already run in shared environments.

[Wiki home](https://github.com/toon-van-berkel/WaterDefender/wiki) · [Repository README](https://github.com/toon-van-berkel/WaterDefender#readme)
