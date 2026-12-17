![Styling Framework — Design and implementation conventions](assets/banners/palette.png)

Stylesheets live in `resources/css/`. Use the shared SCSS variables, Tailwind utilities and existing Blade components.

## Stylesheet organization

| Location                                           | Responsibility                                                     |
| -------------------------------------------------- | ------------------------------------------------------------------ |
| `app.css` / `app.scss`                             | CSS and SCSS entry points.                                         |
| `variable.scss`                                    | Shared styling variables.                                          |
| `base.scss`                                        | Base styling.                                                      |
| `resources/css/components`                         | Reusable component styles.                                         |
| `resources/css/layout`                             | Header, footer, sidebar and shared layout styles.                  |
| `resources/css/pages`                              | Page-specific styles.                                              |
| `resources/css/mixins` / `resources/css/utilities` | Shared patterns and utilities, including accessibility and motion. |

The project uses SCSS and Tailwind CSS. Review the existing styles before introducing new rules.

## Implementation conventions

- Reuse shared color, typography and spacing variables instead of duplicating values.
- Prefer existing [UI Components](https://github.com/toon-van-berkel/WaterDefender/wiki/UI-Components) for buttons, dialogs, forms, navigation and repeated content.
- Keep shared styles in their relevant component or layout stylesheet; reserve page styles for page-specific behavior.
- Use semantic HTML, accessible labels, visible keyboard focus and clear validation feedback. Do not rely on color alone to communicate state.
- Maintain responsive layouts and verify the agreed browser and viewport coverage in [Automated Tests](https://github.com/toon-van-berkel/WaterDefender/wiki/%5BDoD%5D-Automated-tests).
- Follow the project's configured formatting using `npm run format`.

## Design reference

[View the WaterDefender design in Figma](https://www.figma.com/design/hGwwxIlItXOqkWtlkIBZys/WaterDefender?node-id=401-2110&t=s6K0Yj0ujWUZWVUX-1). The project team has shared this design for public viewing. Use it as the visual reference and the current implementation for the available component API.

Return to the [Definition of Done](https://github.com/toon-van-berkel/WaterDefender/wiki/Definition-of-Done).
