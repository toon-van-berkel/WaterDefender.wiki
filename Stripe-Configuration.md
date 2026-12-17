![Stripe Configuration — Sandbox payments, subscriptions and webhooks](assets/banners/payment.png)

[Account](#1-create-or-access-a-stripe-account) · [Payment methods](#2-configure-payment-methods) · [Product](#3-create-the-permanent-monthly-donation-product) · [Dashboard settings](#4-set-dashboard-billing-and-email-preferences) · [Environment](#5-configure-laravels-environment) · [Local webhooks](#6-forward-stripe-webhooks-locally) · [Hosted webhooks](#7-register-a-hosted-webhook-endpoint) · [Verify](#8-verify-the-integration)

WaterDefender is a fictional educational project. All environments must use Stripe sandbox/test credentials and simulated payments. Never switch to live payments for the project demonstration.

## 1. Create or access a Stripe account

1. Create a [Stripe account](https://dashboard.stripe.com/register), or request access to the existing WaterDefender Stripe account from its owner.
2. Select or create a **Sandbox** in the Dashboard. Keep the same sandbox selected throughout the steps below, including in the Stripe CLI. Do not copy the product or credentials into live mode.
3. Open [API keys](https://dashboard.stripe.com/apikeys) in that sandbox. Retrieve the publishable test key (prefix `pk_test_`) and the secret test key (prefix `sk_test_`). The secret key is only for the Laravel server; never expose or commit it.

See the official [sandbox guide](https://docs.stripe.com/sandboxes) and [API key guide](https://docs.stripe.com/keys).

## 2. Configure payment methods

In the selected sandbox, open [Settings → Payments → Payment methods](https://dashboard.stripe.com/settings/payment_methods). Select the payment method configuration used by the application.

1. Enable **SEPA Direct Debit**. Check that the details show **Recurring payments: Yes**.
2. Enable **iDEAL | Wero**. Open its details and, under **Configure payment types**, enable both **One time payments** and **Recurring payments**.

| Payment method                   | Dashboard configuration                                | Required for                                                                    |
| -------------------------------- | ------------------------------------------------------ | ------------------------------------------------------------------------------- |
| iDEAL / Wero (`ideal`)           | Enabled; One time payments: On; Recurring payments: On | One-time donations and the initial payment that establishes a monthly agreement |
| SEPA Direct Debit (`sepa_debit`) | Enabled; Recurring payments: Yes                       | Automatic subsequent EUR collections and payment-details updates                |

These payment method settings were confirmed during the project's sandbox setup on 14 December 2026. Verify them in each new sandbox. Enabling recurring payments for iDEAL does not mean customers are charged automatically using iDEAL itself; subsequent automatic collections use the SEPA mandate.

WaterDefender selects the permitted payment method in code. The initial monthly iDEAL payment is intended to establish the reusable SEPA mandate; the payment-details change is a separate Checkout setup session. No card/PayPal form is required. All amounts are EUR, and checkout disables adaptive pricing. The application validates amounts from €1.00 to €999,999.99 with at most two decimal places. Stripe and the payment method may impose additional limits.

Verify the availability and enablement of iDEAL and SEPA in the selected sandbox. The Dashboard may show iDEAL/Wero naming differently from the API identifier. See [Stripe payment methods](https://docs.stripe.com/payments/payment-methods/overview) and [Stripe subscriptions with iDEAL and SEPA Direct Debit](https://docs.stripe.com/billing/subscriptions/ideal).

Payment methods are selected in `StripeCheckoutService.php` and `StripeRecurringDonationService.php`.

## 3. Create the permanent monthly donation product

1. Open the sandbox's [Product catalog](https://dashboard.stripe.com/test/products).
2. Create one active product named **WaterDefender Monthly Donation** (the exact display name is not used as a key).
3. Copy the Product ID, beginning with `prod_`. Use the **product ID**, not a `price_` identifier.
4. Keep this product active while subscriptions reference it. WaterDefender creates dynamic monthly EUR prices under the product for the actual chosen donation amount, including amount changes. If the Dashboard requires a default price on creation, this does not become the application's fixed donation amount.

The code uses `price_data` and creates prices dynamically; no separate manually configured price per donation amount is needed. A one-time checkout creates its own inline product data. When the amount is actually changed, the application creates a price under the configured product. Saving an unchanged amount returns without updating the subscription. See [Stripe products and prices](https://docs.stripe.com/products-prices/manage-prices).

## 4. Set Dashboard billing and email preferences

The following configuration is the WaterDefender development sandbox baseline. The payment method configuration was confirmed on 14 December 2026; subscription and recovery settings were checked against Dashboard exports and screenshots dated 17 December 2026. Apply this baseline to each new sandbox; this is not a record of other existing Stripe accounts.

### General customer emails

Open [Settings → Business → Customer emails](https://dashboard.stripe.com/settings/emails). The project previously confirmed these values.

| Setting                                    | Value                 |
| ------------------------------------------ | --------------------- |
| Successful payment receipts                | Off                   |
| Refund emails                              | Off                   |
| SEPA Direct Debit initiation notifications | On                    |
| Email language                             | English               |
| Sending domain                             | Stripe sending domain |

Keep required SEPA debit and mandate notifications enabled.

### Subscriptions and emails

Open [Settings → Billing → Subscriptions and emails](https://dashboard.stripe.com/settings/billing/subscriptions).

| Section                                         | Setting                                                                         | Value                              |
| ----------------------------------------------- | ------------------------------------------------------------------------------- | ---------------------------------- |
| Email notifications and customer management     | Send a reminder email 7 days before a trial ends                                | Off                                |
| Email notifications and customer management     | Send emails about upcoming renewals                                             | Off                                |
| Email notifications and customer management     | Send emails about expiring cards                                                | Off                                |
| Email notifications and customer management     | Send emails when card payments fail                                             | Off                                |
| Email notifications and customer management     | Send emails when bank debit payments fail                                       | Off                                |
| Manage free trial messaging                     | Add a one-time trial-over statement descriptor                                  | Off                                |
| Prevent failed payments                         | Upcoming renewal events                                                         | 7 days before renewal              |
| Manage payments that require confirmation       | Request 3D Secure for Billing payments that match Radar rules                   | Off                                |
| Manage payments that require confirmation       | Send a Stripe-hosted link for customers to confirm their payments when required | Off                                |
| Manage payments that require confirmation       | Subscription status after a recurring payment is incomplete for 15 days         | Cancel the subscription            |
| Manage payments that require confirmation       | Invoice status after a payment is incomplete for 15 days                        | Leave the invoice as-is            |
| Manage failed payments                          | Subscription is active when                                                     | Its most recent invoice is settled |
| Manage failed payments                          | First payment attempt for a renewal fails                                       | Leave the subscription past-due    |
| Manage failed payments                          | All payment retries fail (subscription)                                         | Cancel the subscription            |
| Manage failed payments                          | All payment retries fail (invoice)                                              | Leave the invoice past-due         |
| Manage disputed payments                        | If a dispute is opened on a recurring card payment                              | Leave the subscription past-due    |
| Manage subscription credit prorations (preview) | Deferral behavior                                                               | Never deferred                     |
| Manage invoices sent to customers               | Send finalized invoices to customers                                            | On                                 |
| Manage invoices sent to customers               | Send reminders if a recurring invoice hasn't been paid                          | Off                                |
| Manage invoices sent to customers               | Send credit notes to customers                                                  | On                                 |
| Manage invoices sent to customers               | Subscription status after invoice is past due by 60 days                        | Leave the subscription past-due    |
| Manage invoices sent to customers               | Invoice status after invoice is past due by 60 days                             | Leave the invoice past-due         |
| Default billing mode                            | Dashboard billing mode                                                          | Flexible and hide classic          |

The 15-day setting applies to payments requiring confirmation; it is not the lifetime of an initial incomplete Checkout subscription. The 60-day rules apply to invoices sent to customers for manual payment, not automatic SEPA collection. The application explicitly requests flexible billing for subscription Checkout. The Dashboard billing mode affects Dashboard-created subscriptions, Payment Links and pricing tables; the API billing mode is separate.

### Revenue recovery

Open [Billing → Revenue recovery → Retries](https://dashboard.stripe.com/revenue-recovery/retries), select **Manage** under **Local payment methods**, then expand **SEPA Direct Debit**.

| Setting                        | Value             |
| ------------------------------ | ----------------- |
| SEPA Direct Debit retry toggle | On                |
| Retry type                     | Automatic retries |
| Retry up to                    | 2 times           |
| Within                         | 14 days           |
| Custom retries                 | Off               |

This permits up to two retries after the original payment attempt. Other local debit methods shown in retry settings are disabled in Billing and are not used by WaterDefender. Open [Revenue recovery → Emails](https://dashboard.stripe.com/revenue-recovery/emails) and keep failed card, failed bank debit and expiring card emails off. The first-failure and exhausted-retry outcomes match the Subscriptions and emails settings.

WaterDefender sends its own payment confirmations and lifecycle notifications synchronously through Laravel Mail; Stripe notifications remain separate. The application submits subscription amount changes with `proration_behavior=none` and does not request a new billing anchor. The payment-details change has its own mandate confirmation flow. A Stripe Customer Billing Portal configuration is not required by the implementation.

Do not create a real subscription or use a live bank account to test these settings. Stripe's sandbox test helpers may be used for eligible subscription scenarios.

## 5. Configure Laravel's environment

Copy values into the local project-root `.env` file (not `.env.example`):

```dotenv
APP_URL=http://localhost:8000

STRIPE_KEY=pk_test_YOUR_PUBLISHABLE_KEY
STRIPE_SECRET=sk_test_YOUR_SECRET_KEY
STRIPE_WEBHOOK_SECRET=whsec_YOUR_LISTENER_OR_ENDPOINT_SECRET
STRIPE_MONTHLY_DONATION_PRODUCT_ID=prod_YOUR_SANDBOX_PRODUCT_ID
```

| Variable                             | Source and purpose                                                                                 |
| ------------------------------------ | -------------------------------------------------------------------------------------------------- |
| `STRIPE_KEY`                         | Dashboard publishable key, used by Stripe.js/Elements                                              |
| `STRIPE_SECRET`                      | Dashboard secret test API key, used by the Laravel Stripe SDK                                      |
| `STRIPE_WEBHOOK_SECRET`              | Webhook signing secret from the CLI listener (local) or its registered Dashboard endpoint (hosted) |
| `STRIPE_MONTHLY_DONATION_PRODUCT_ID` | Active product ID in the same sandbox, used for monthly Checkout and amount changes                |

Configuration is defined in `services.php` and `.env.example`. Do not use any of the placeholder values literally. Keep `.env`, the Stripe secret key and webhook signing secret out of the public repository. Do not confuse the webhook secret with the API secret. Use the actual application URL when working with Herd or a hosted environment.

## 6. Forward Stripe webhooks locally

Install the [Stripe CLI](https://docs.stripe.com/cli/install). Authenticate with the correct sandbox, then start the listener from a separate terminal:

```bash
stripe login
stripe listen --forward-to http://localhost:8000/stripe/webhook --events checkout.session.completed,checkout.session.async_payment_succeeded,checkout.session.async_payment_failed,checkout.session.expired,invoice_payment.paid,invoice.payment_failed,customer.subscription.updated,customer.subscription.deleted,charge.refunded,refund.created,refund.updated,refund.failed,charge.dispute.created,charge.dispute.updated,charge.dispute.closed
```

If using Laravel Herd, replace the forward URL with `https://waterdefender.test/stripe/webhook`. If the local certificate is not trusted by the CLI, correct the local TLS configuration rather than disabling verification for deployed environments.

Copy the `whsec_` value printed by this listener into `STRIPE_WEBHOOK_SECRET`, then clear Laravel's configuration cache:

```bash
php artisan optimize:clear
```

Keep the listener running. Restart long-running Laravel processes if they retain old configuration. Never reuse the CLI signing secret for a hosted Dashboard endpoint.

## 7. Register a hosted webhook endpoint

For each hosted environment, register an HTTPS endpoint in the same sandbox through [Stripe Workbench → Webhooks](https://dashboard.stripe.com/webhooks):

- Development: `https://dev.waterdefender.eu/stripe/webhook`
- Hosted demonstration: `https://waterdefender.eu/stripe/webhook`

Use an environment-specific endpoint signing secret and ideally an independent sandbox for each environment to prevent events and product data from crossing environments. Configure the following events, taken from the current webhook controller:

| Event group      | Events                                                                                                                                        |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| Checkout         | `checkout.session.completed`, `checkout.session.async_payment_succeeded`, `checkout.session.async_payment_failed`, `checkout.session.expired` |
| Invoice payments | `invoice_payment.paid`, `invoice.payment_failed`                                                                                              |
| Subscriptions    | `customer.subscription.updated`, `customer.subscription.deleted`                                                                              |
| Refunds          | `charge.refunded`, `refund.created`, `refund.updated`, `refund.failed`                                                                        |
| Disputes         | `charge.dispute.created`, `charge.dispute.updated`, `charge.dispute.closed`                                                                   |

Select the event format/API version that delivers the event objects expected by the installed Stripe PHP SDK and current controller. In particular, `invoice_payment.paid` is not interchangeable with `invoice.paid`; do not change the event without changing and testing the application.

See [Stripe webhook documentation](https://docs.stripe.com/webhooks) and `StripeWebhookController.php`.

## 8. Verify the integration

- Confirm all four Stripe values are from the intended sandbox/environment.
- Start the Laravel application, relevant background services, and the Stripe CLI listener for local tests.
- Open the donation form and complete a test iDEAL payment, checking the result page, webhook response, donation history and email/receipt.
- Test cancellation, pending/failure, a monthly donation with consent and subscription creation, and a payment-details change using sandbox authorisation.
- Check webhook delivery history and Laravel logs for signature or product errors. Never print secret values.
- Confirm that amount changes retain billing schedule and that duplicate events do not create duplicate donations.
- Run the automated tests. Stripe test fixtures and mocks do not replace end-to-end testing against the chosen sandbox.

## 9. Integration boundaries

`StripeWebhookController.php` has no explicit handler for `invoice.upcoming`, `invoice.created` or `customer.subscription.trial_will_end`. The seven-day Dashboard event timing is a confirmed sandbox preference, not evidence that Laravel sends an advance renewal reminder. Stripe owns the configured retry schedule; the application synchronizes verified paid and failed invoices and can send failure and matching recovery notices. Refund notices are implemented; a separate dispute email is not established by the adjustment handler.

The signed webhook is processed by resource identifiers and unique records, not a persistent event-ID deduplication ledger. Email delivery uses separate idempotency records, but a crash between transport acceptance and recording the sent state can leave an ambiguous status. No scheduled mail replay command was identified.

Subscription state: `StripeRecurringDonationService.php`. Email retries and status: `EmailDeliveryService.php`.

Return to the [Wiki home](https://github.com/toon-van-berkel/WaterDefender/wiki).
