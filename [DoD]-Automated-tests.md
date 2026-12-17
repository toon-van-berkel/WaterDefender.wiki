![Automated Tests — Test categories, commands and coverage](assets/banners/test.png)

[Commands](#run-the-checks) · [Locations](#test-locations) · [Helpers](#test-helpers) · [Browser setup](#browser-test-setup) · [Responsive](#responsive-coverage) · [Accessibility](#accessibility-and-performance) · [CI](#ci-scope) · [Previous results](#previous-test-run)

## Run the checks

```bash
composer run test
php artisan test
node --experimental-test-module-mocks --test tests/Unit/*.test.mjs
```

Use `php artisan test --filter=TestName` for focused PHP testing. The Composer quality script includes formatting/static analysis and PHP tests; the individual PHP command runs the test suite only. See [Local Development](https://github.com/toon-van-berkel/WaterDefender/wiki/Local-Development) for the full command reference.

For Stripe scenarios, use the test fixtures or the sandbox workflow in [Stripe Configuration](https://github.com/toon-van-berkel/WaterDefender/wiki/Stripe-Configuration). Never make live payments as part of testing.

Every user story requires at least three automated test cases covering the categories below. Add further cases for distinct business rules, permissions and regressions.

## Test categories

| Category         | Purpose                                                             | Example                                                                        |
| ---------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| Sunny day        | Verify the expected success path with valid input.                  | A valid donation is recorded after payment verification.                       |
| Rainy day        | Verify invalid inputs, boundary values, failures and unusual state. | An expired or failed payment does not create a paid donation.                  |
| Abuse / security | Verify that malicious or unauthorized actions are rejected.         | A user cannot view another donor's receipt or submit manipulated payment data. |

Include relevant validation, authorization and safe handling of user-provided content. Use isolated test data, factories and mocks rather than real payment credentials or donor records.

## Test locations

| Location             | Purpose                                                                                 |
| -------------------- | --------------------------------------------------------------------------------------- |
| `tests/Feature`      | Laravel feature tests, including routes, authorization, Livewire and database behavior. |
| `tests/Unit`         | Isolated PHP and JavaScript behavior.                                                   |
| `tests/Browser`      | Browser scenarios for user-facing flows.                                                |
| `tests/Support`      | Shared activity, donation, access and Stripe test helpers.                              |
| `database/factories` | Test data for database models.                                                          |

Reuse existing helpers where appropriate. Tests should verify the observable behavior, not rely on implementation details unnecessarily. Add regression tests when fixing defects.

## Browser coverage

Target: Chrome, Firefox and Safari. The checked-in spec runs Chrome only; CI does not run the full browser matrix. Record browser results separately from server-side PHP tests.

## Responsive coverage

Verify each user-facing story at representative widths in the agreed categories and check relevant breakpoint boundaries.

| Category           | Viewport width    | Example width |
| ------------------ | ----------------- | ------------- |
| Mobile             | Below 600 px      | 375 px        |
| Tablet portrait    | 600–899 px        | 768 px        |
| Tablet landscape   | 900–1199 px       | 1024 px       |
| Standard monitor   | 1200–1799 px      | 1440 px       |
| Widescreen monitor | 1800 px and above | 1920 px       |

Verify layout, readable text, keyboard navigation, visible focus, interactions, and error states where relevant. These are test categories, not a specification of the application's CSS breakpoints.

## Test helpers

| Helper                                     | Purpose                                                          |
| ------------------------------------------ | ---------------------------------------------------------------- |
| `tests/Pest.php`                           | Extends test case and applies `RefreshDatabase` to feature tests |
| `tests/TestCase.php`                       | Base Laravel test case                                           |
| `tests/Support/StripeCheckoutFixtures.php` | Synthetic Stripe Session objects                                 |
| `tests/Support/DonationFixtures.php`       | Pending checkout, paid session and subscription fixtures         |
| `tests/Support/RouteAccess.php`            | Role-based route access datasets and assertions                  |
| `tests/Support/ActivityLogs.php`           | Activity test helpers                                            |

## Security coverage

Representative tests

- `tests/Feature/Auth/AuthenticationSessionsTest.php`
- `tests/Feature/Auth/LivewireAuthorizationTest.php`
- `tests/Feature/Auth/PasswordResetTest.php`
- `tests/Feature/AuthorizationPolicyTest.php`
- `tests/Feature/Routes/AdminTest.php`
- `tests/Feature/Routes/SupportTest.php`
- `tests/Feature/Support/ChannelAccessTest.php`
- `tests/Feature/Admin/AccountDisablingTest.php`
- `tests/Feature/Admin/UserRoleManagementTest.php`
- `tests/Feature/GuestActivationPageTest.php`
- `tests/Feature/GuestRegistrationRecoveryTest.php`

These tests do not establish end-to-end chat confidentiality.

`ChannelAccessTest.php` specifically tests role-channel authorization.

## Browser-test setup

`tests/Browser/donation-steps.spec.cjs` imports `@playwright/test`.

Chrome channel; local HTTPS (certificate errors ignored locally); desktop/mobile, SEPA keyboard disclosure, focus/scroll and reduced-motion checks.

### Dependency gap

`package.json` does not declare `@playwright/test` or a browser-test script.

Prerequisites: separately installed Playwright, Chrome and a running local HTTPS application. Run:

```bash
npx --no-install playwright test tests/Browser/donation-steps.spec.cjs
```

Browser setup and execution have not been verified.

## Accessibility and performance

**Implemented accessibility measures**

- Semantic labels and required indicators.
- Native disclosure elements.
- Keyboard-operated dropdowns.
- Focus management in dialogs.
- Live regions for playground information.
- Reduced-motion browser test.
- Responsive layout assertions.

**Limitations**

- No automated axe integration was identified.
- No full accessibility conformance audit was performed.
- No load-testing framework or benchmark suite was identified.
- Physics unit tests verify correctness, not frame-rate targets.
- No code coverage percentage was measured.

## CI scope

The CI workflow runs PHP 8.4 with Node 22, runs `composer setup` and `composer ci:check`, and does not explicitly execute Node unit tests, browser tests or frontend formatting checks. Coverage is disabled. Local Volta pins are Node 26.13.1 and npm 12.2.3. See `tests.yml`.

## Previous test run

Isolated run: [develop commit 535c0f2](https://github.com/toon-van-berkel/WaterDefender/commit/535c0f22152312df79cc1bca920adac2ff4462bc) — PHP 8.5.13, Node 26.13.1, in-memory SQLite, array mail, null broadcast.

| Check                 | Result                       |
| --------------------- | ---------------------------- |
| PHP tests             | 459 passed, 1,989 assertions |
| PHP test duration     | 32.56 seconds                |
| JavaScript unit tests | 9 passed, 0 failed           |
| Final exit codes      | 0                            |

Used a temporary Vite hot-file marker and tracked assets for server-side rendering. Not run: browser tests, Pint, PHPStan, coverage, live Stripe or real email. Results apply only to this commit.

## Record test evidence

Include the user story, scenario, expected result, actual result and browser/viewport where applicable in the pull request or associated test record. Note any checks that are not applicable or still outstanding.

Return to the [Definition of Done](https://github.com/toon-van-berkel/WaterDefender/wiki/Definition-of-Done).
