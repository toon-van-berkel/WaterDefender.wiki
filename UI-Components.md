![UI Components — Reusable Blade controls and interfaces](assets/banners/components.png)

Reusable Blade components live in `resources/views/components/`. See [Styling Framework](https://github.com/toon-van-berkel/WaterDefender/wiki/Styling-Framework) for CSS conventions.

### Shared interface components

Use existing components rather than duplicating markup. Check the component props when modifying an interface.

| Component                                          | Purpose and key interface                                                                                                                                                           |
| -------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `button.blade.php`                                 | `<x-button>`; variants `main`, `cta`, `alt`, `ex`, `blank`, `off`, `danger`; sizes `sm`, `md`, `lg`. Supports `href`, `type`, `disabled`, `full-width`, `icon` and `icon-position`. |
| `popup.blade.php`                                  | `<x-popup>` requires `id`, `title`, `close-action`; optional `error` and `return-focus`. Uses a modal dialog, slot, and restores focus on teardown.                                 |
| `action-menu.blade.php`                            | `<x-action-menu>` receives `id` and optional `label`; provide actions in its slot.                                                                                                  |
| `dropdown.blade.php`                               | `<x-dropdown>` takes `name`, `label`, `options`, optional `placeholder`, `disabled`; selection updates the named Livewire property.                                                 |
| `tooltip.blade.php`                                | `<x-tooltip>` takes `id` and `text`; supply its target in the slot and associate it with the tooltip when appropriate.                                                              |
| `icon.blade.php`                                   | `<x-icon>` takes `name`, optional `size` and `color`; it renders an existing SVG component. Provide a meaningful label on icon-only controls.                                       |
| `input-field.blade.php`                            | `<x-forms.input-field>` takes `name`, `label`, optional `type`, `required`, `requirements`; includes password visibility handling.                                                  |
| `amount-input.blade.php`                           | `<x-forms.amount-input>` provides a labelled numeric input with `id`, `label`, optional `step`, currency slot and supplementary content.                                            |
| `segmented-control.blade.php`                      | `<x-forms.segmented-control>` receives `name`, `options`, optional `legend` and disabled option values; forwards Livewire model binding to radio inputs.                            |
| `collapsible-section.blade.php`                    | `<x-forms.collapsible-section>` takes `title`, optional `expanded` and `native`; renders a native details element or controlled disclosure.                                         |
| `multi-step.blade.php` / `step-progress.blade.php` | Wrap the multi-step form with `<x-forms.multi-step>` and present its progress through `<x-forms.step-progress>` with `steps`, `current` and optional `labels`.                      |
| `pagination.blade.php`                             | `<x-pagination>` takes a paginator, optional result/navigation labels and scrolling targets.                                                                                        |
| `sepa-authorisation.blade.php`                     | `<x-sepa-authorisation>` takes `consent-model`, optional `amount`, `label` and `disclosure-label`; server-side consent validation remains mandatory.                                |
| `editorial-card.blade.php`                         | Reusable linked news/project card with image, alternate text, title and action.                                                                                                     |
| `site-hero.blade.php`                              | Reusable public page hero with a background and optional title ID.                                                                                                                  |
| `feature-row.blade.php`                            | Reusable image/content row using label, title, visual slot and optional reverse layout.                                                                                             |
| `image-gallery.blade.php` / `wave-split.blade.php` | Reusable photographic layouts with clipped images and configurable placement.                                                                                                       |
| `statistics-list.blade.php`                        | Present value/label pairs consistently.                                                                                                                                             |
| `faq-item.blade.php`                               | Native question-and-answer disclosure accepting a question.                                                                                                                         |

#### Feature-specific components

- `resources/views/components/layout`: navbar, public navigation links, footer, breadcrumbs, dashboard sidebar/navigation, support chat and decorative section layout.
- `resources/views/components/donations`: active monthly donations, history, dashboard header and PDF receipt download.
- `playground.blade.php` and `playground-information.blade.php`: donor impact visualization and accessible object details.
- `success-overlay.blade.php`: transition following supported authentication events.
- `details.blade.php`: staff-facing supporter information.
- `resources/views/components/svg`: project icon implementations; use `<x-icon>` where appropriate.

Recheck component props in the file when changing a component; update related tests and this page.

[Wiki home](https://github.com/toon-van-berkel/WaterDefender/wiki) · [Repository README](https://github.com/toon-van-berkel/WaterDefender#readme)
