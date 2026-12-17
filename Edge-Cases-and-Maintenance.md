![Edge Cases & Maintenance — Failure handling, regression tests and operational follow-up](assets/banners/tools.png)

## Edge Cases & Error Handling

Expected application behavior and regression tests. Rerun tests on the release branch.

| Scenario | Handling | Relevant test |
| --- | --- | --- |
| Repeated checkout submission | Reuses the existing Stripe session for unchanged input; serializes creation by checkout scope and expires an old eligible session before replacement. If payment has started or status cannot be verified, replacement is blocked. | `DonationCheckoutReuseTest.php` |
| Pending, failed or cancelled payment | A paid record is not created until Stripe confirms payment. A bank authentication in progress can be resumed rather than starting a second payment. A verified paid checkout is not downgraded by a late unpaid event. | `DonationResultTest.php`, `StripeCheckoutStatusTest.php` |
| Duplicate webhook or inconsistent payment | Verifies the signed payload and provider state; checks checkout identity, currency and amount. Unique provider references and transactional persistence prevent duplicate records. | `GuestDonationTest.php`, `DonationLoggingTest.php` |
| Guest using a registered email | Does not link a guest donation to an existing registered account solely by email or restore a disabled account. Eligible guests may activate a provisional account and retain its donation history. | `GuestDonationTest.php` |
| Guest activation links and profile import | Signed link expires after 30 minutes and is bound to the current email and a stored token hash. Reissued links supersede older tokens. Eligible donor information can be imported only after explicit review and consent. | `GuestActivationPageTest.php`, `GuestProfileImportTest.php`, `GuestRegistrationRecoveryTest.php` |
| Abandoned donation forms | Drafts expire after 30 minutes of inactivity. Seven-day-old abandoned pending checkout snapshots are purged only after Stripe confirms a terminal unpaid state; failed verification or unresolved payments are retained. Completing an earlier checkout does not discard a newer draft. | `DonationDraftRetentionTest.php`, `ExpiredCheckoutCleanupTest.php` |
| Monthly checkout without mandate consent | Checkout and eligible retries require direct debit authorization; incomplete checkouts can resume where permitted. Expired monthly checkouts are treated as historical. | `DonationDonorDetailsTest.php`, `MonthlyCheckoutRetryTest.php` |
| Subscription changes or failed payments | Separate amount and payment-detail changes; amount changes request no prorations and no new billing anchor. A new SEPA setup supersedes older setups and leaves the existing payment method until verification succeeds. Historical subscriptions cannot be resumed. Invoice failures synchronize state and trigger notices. | `MonthlyDonationManagementTest.php`, `MonthlyCheckoutRetryTest.php` |
| Changing personal or billing details | Initial monthly payment keeps the submitted snapshot; later monthly payments use updated profile details where applicable. Profile changes require explicit consent during donation and do not rewrite previous receipts. | `RecurringSnapshotTest.php`, `DonationAddressTest.php` |
| Refunds and disputes | Separate adjustment records preserve the original donation while deriving paid, partially refunded, refunded and dispute statuses. | `Donation.php`, `DonationEmailTest.php` |
| Email sending failure | Logs pending, sent or failed status and attempts, with cache locks and idempotency keys. A failed send is logged as failed. Reprocessing an applicable payment event can retry delivery; no scheduled mail retry command is registered. | `EmailDeliveryService.php`, `DonationResultTest.php` |
| Unauthorized donation access or overlapping IDs | Individual donation details and monthly management resolve distinct models and enforce ownership. Personal overview state remains scoped even for staff. | `DonationDetailsTest.php`, `AuthorizationPolicyTest.php` |
| Account switching, logout or staff role removal | Protected Livewire hydration checks owner/session fingerprint and reevaluates required authorization, rejecting old or unauthorized state. | `LivewireAuthorizationTest.php` |
| Email address changes | Equivalent normalized addresses do not trigger unnecessary password prompts; actual address changes require the current password and compare with persisted state. | `ProfileEditingTest.php` |

### Security and operational boundaries

- Never trust frontend totals, role values, or a redirect as evidence of a verified payment or authorization. Validate input and authorizations at the server boundary.
- The Stripe webhook is exempt from browser CSRF protection because it authenticates the original payload using a signed Stripe header. Keep the signing secret environment-specific.
- Receipt downloads are owner-authorized and use a private, no-store response. Avoid logging donor snapshots, tokens or secrets.
- Use only sandbox payments in this educational project, including its hosted demonstration. Do not send real customer mail from a local environment.
- Unique database keys and transactions protect application records; external mail delivery and provider/network failures still require monitoring and reconciliation.

## Maintenance

Before deploying an update:

- Run the release checks in [Automated Tests](https://github.com/toon-van-berkel/WaterDefender/wiki/%5BDoD%5D-Automated-tests).
- Follow the [Deployment](https://github.com/toon-van-berkel/WaterDefender/wiki/Deployment) procedure for database backups, service supervision, scheduler execution and post-deployment checks.
- Review failed webhooks, email-delivery records and application logs.
- Update the affected documentation, tests, configuration and ERD when changing the implementation.

### Feature boundaries

- Donation totals represent gross recorded amounts; refunds and disputes are recorded separately.
- Disabling an account does not cancel its Stripe subscriptions.
- Visitor chat requires fictional data in the demonstration environment. See [Support & Real-time Chat](https://github.com/toon-van-berkel/WaterDefender/wiki/Support-and-Realtime) for the current broadcast configuration.

See [Interactive Playground](https://github.com/toon-van-berkel/WaterDefender/wiki/Interactive-Playground), [Administration & Activity](https://github.com/toon-van-berkel/WaterDefender/wiki/Administration-and-Activity) and [Troubleshooting](https://github.com/toon-van-berkel/WaterDefender/wiki/Troubleshooting).

[Wiki home](https://github.com/toon-van-berkel/WaterDefender/wiki) · [Repository README](https://github.com/toon-van-berkel/WaterDefender#readme)
