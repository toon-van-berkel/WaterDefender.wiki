![Developer documentation — Setup, architecture and development standards](assets/banners/home.png)

Welcome to the WaterDefender developer Wiki. This educational project demonstrates donation and supporter workflows with Laravel and Livewire. Use fictional donor data and Stripe sandbox payments in demonstration environments.

Start with the [repository README](https://github.com/toon-van-berkel/WaterDefender#readme) for an overview, installation instructions, ERD, deployment and edge cases. The Wiki provides the detailed technical and team references.

### Getting started

- [Local Development](https://github.com/toon-van-berkel/WaterDefender/wiki/Local-Development) — Requirements, installation, environment variables, Herd and Mailpit.
- [Stripe Configuration](https://github.com/toon-van-berkel/WaterDefender/wiki/Stripe-Configuration) — Sandbox account, payment methods, product, keys, billing preferences and webhooks.
- [Accounts & Seeders](https://github.com/toon-van-berkel/WaterDefender/wiki/Accounts-and-Seeders) — Local test data and first staff provisioning.

### Technical documentation

- [Application Architecture](https://github.com/toon-van-berkel/WaterDefender/wiki/Application-Architecture) — Laravel services, components, roles and donation lifecycle.
- [Database & ERD](https://github.com/toon-van-berkel/WaterDefender/wiki/Database-ERD) — Entity relationships, schema and migration conventions.
- [Routes & Permissions](https://github.com/toon-van-berkel/WaterDefender/wiki/Routes-and-Permissions) — Endpoints, access roles and ownership.

### Features

- [Interactive Playground](https://github.com/toon-van-berkel/WaterDefender/wiki/Interactive-Playground) — Illustrative impact, sprite catalogue, grouping, physics and facts.
- [Support & Real-time Chat](https://github.com/toon-van-berkel/WaterDefender/wiki/Support-and-Realtime) — Chat sessions, conversations, staff inbox and broadcasting.
- [Administration & Activity](https://github.com/toon-van-berkel/WaterDefender/wiki/Administration-and-Activity) — Donation totals, user management and audit records.

### Operations

- [Deployment](https://github.com/toon-van-berkel/WaterDefender/wiki/Deployment) — Hosting environments, configuration, updates and background services.
- [Edge Cases & Maintenance](https://github.com/toon-van-berkel/WaterDefender/wiki/Edge-Cases-and-Maintenance) — Failure handling, regression tests and operational follow-up.
- [Troubleshooting](https://github.com/toon-van-berkel/WaterDefender/wiki/Troubleshooting) — Diagnostics for common problems.

### Development standards

- [Definition of Done](https://github.com/toon-van-berkel/WaterDefender/wiki/Definition-of-Done) — Team acceptance and review checklist.
- [Automated Tests](https://github.com/toon-van-berkel/WaterDefender/wiki/%5BDoD%5D-Automated-tests) — Test categories, commands, browser and responsive coverage.
- [Styling Framework](https://github.com/toon-van-berkel/WaterDefender/wiki/Styling-Framework) — Design and implementation conventions.
- [UI Components](https://github.com/toon-van-berkel/WaterDefender/wiki/UI-Components) — Reusable Blade controls and their interfaces.

## Maintaining this documentation

Update the relevant page whenever an implementation, schema, configuration or team convention changes. Review changes against the release branch and keep commands, diagrams and file names current. Never include a populated environment file, credentials, personal donor data or private infrastructure details.
