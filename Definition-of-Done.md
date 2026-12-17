![Definition of Done — Team acceptance and review checklist](assets/banners/checklist.png)

A user story is done when its acceptance criteria are met and the applicable team quality checks have been completed. Use this checklist during development and pull request review.

## Acceptance checklist

- [ ] The user story meets its acceptance criteria.
- [ ] At least three automated tests cover the story: a normal case, an adverse/edge case and an abuse/security case. See [Automated Tests](https://github.com/toon-van-berkel/WaterDefender/wiki/%5BDoD%5D-Automated-tests).
- [ ] Browser and responsive checks cover the agreed browsers and screen-width categories.
- [ ] Factories are available for the relevant database models used in tests. Modal dialogs, when relevant, are covered by interaction checks.
- [ ] The interface conforms to WCAG AA. Use the team's [WCAG tester](https://github.com/toon-van-berkel/toons-wcag-tester) and manual accessibility checks; an automated check alone does not establish conformance.
- [ ] The page meets the team's performance target: total page loading time below 700 ms with a database of 1 million entries. Record the test environment, dataset and measurement so results are comparable.
- [ ] PHP and frontend code are formatted using the project's configured formatters, Laravel Pint and Prettier.
- [ ] The implementation follows the [Styling Framework](https://github.com/toon-van-berkel/WaterDefender/wiki/Styling-Framework) and reuses [UI Components](https://github.com/toon-van-berkel/WaterDefender/wiki/UI-Components) where applicable.

## Before requesting review

```bash
composer run lint
npm run format
composer run test
npm run format:check
node --experimental-test-module-mocks --test tests/Unit/*.test.mjs
```

Open a pull request with a description, the related user story and relevant test evidence. Check the CI result and address review feedback before merging. See [Local Development](https://github.com/toon-van-berkel/WaterDefender/wiki/Local-Development) for the command reference.

The browser coverage and performance figures above are acceptance targets, not a claim that the entire application has already passed them.
