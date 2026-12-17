![Interactive Playground — Impact, sprite catalogue, grouping and Matter.js](assets/banners/interactive-playground.png)

The Matter.js playground converts donation totals into illustrative bottle equivalents. It is not a measurement of recovered waste.

[Impact](#impact-calculations) · [Sprites](#sprite-catalogue) · [Grouping](#object-grouping) · [Physics](#physics-and-rendering) · [Fun facts](#fun-facts) · [Modify](#extension-guide) · [Tests](#tests)

## Where to change what

| Task                                                | File                                                                                  |
| --------------------------------------------------- | ------------------------------------------------------------------------------------- |
| Impact rates, denominations, sprite size, fun facts | `config/donation-impact.php`                                                          |
| Impact conversion                                   | `app/Support/DonationImpact.php`                                                      |
| Sprite definitions and default colors               | `objects/objects.registry.js`                                                         |
| SVG templates                                       | `assets/svg/`                                                                         |
| Grouping and compression                            | `objects/grouping/`, `core/playground.budget.js`                                      |
| Collision shapes                                    | `physics/physics.bodies.js`                                                           |
| Physics tuning                                      | `core/playground.config.js`, `physics/physics.config.js`                              |
| Guide, preview and information copy                 | `resources/views/components/playground.blade.php`, `playground-information.blade.php` |
| Lifecycle, interaction and drawing                  | `main.js`, `core/playground.interactions.js`, `objects/objects.renderer.js`           |

JavaScript paths above are relative to `resources/js/components/playground/`.

## Impact calculations

All conversion factors live in `config/donation-impact.php`; `DonationImpact.php` performs the calculations, including `bottlesForEuros()`.

| Metric                   | Formula                  |
| ------------------------ | ------------------------ |
| Bottle equivalents       | `round(euros × 53)`      |
| Plastic equivalent (kg)  | `bottles × 0.02`         |
| Reverse conversion (EUR) | `round(bottles ÷ 53, 2)` |

The dashboard (`ShowDashboard.php`) sums the authenticated user's non-deleted donation amounts, without subtracting refunds or disputes. The landing example uses 3,333 bottle equivalents.

| Input           | Bottle equivalents | Plastic equivalent |
| --------------- | -----------------: | -----------------: |
| €1              |                 53 |            1.06 kg |
| €2.50           |                133 |            2.66 kg |
| €10             |                530 |           10.60 kg |
| €25             |              1,325 |           26.50 kg |
| €50             |              2,650 |           53.00 kg |
| €135            |              7,155 |          143.10 kg |
| Landing example |              3,333 |           66.66 kg |

> [!IMPORTANT]
> These figures are illustrative project constants. Their environmental validity has not been established. The donation amount tooltip in `amount-step.blade.php` should not be interpreted as measured cleanup.

## Sprite catalogue

Each sprite represents its configured denomination, not a literal recovered object. PNG previews apply the registry's default colors; the linked SVG files are the original templates. Bottle labels and caps vary at runtime.

|                                    Sprite                                     | Object / source asset                             | Bottle equivalents | SVG dimensions | Configured visual size |
| :---------------------------------------------------------------------------: | ------------------------------------------------- | -----------------: | -------------- | ---------------------: |
|        <img src="assets/sprites/bottle.png" width="56" alt="Bottle" />        | [Bottle](assets/sprites/bottle.svg)               |                  1 | 16 × 38        |                     30 |
|        <img src="assets/sprites/bag.png" width="56" alt="Small bag" />        | [Small bag](assets/sprites/bag.svg)               |                 10 | 32 × 40        |                     39 |
| <img src="assets/sprites/cardboard-box.png" width="56" alt="Cardboard box" /> | [Cardboard box](assets/sprites/cardboard-box.svg) |                100 | 36 × 32        |                     48 |
|   <img src="assets/sprites/wheelie-bin.png" width="56" alt="Wheelie bin" />   | [Wheelie bin](assets/sprites/wheelie-bin.svg)     |              1,000 | 36 × 48        |                     60 |
|           <img src="assets/sprites/car.png" width="56" alt="Car" />           | [Car](assets/sprites/car.svg)                     |             10,000 | 64 × 32        |                     78 |
|     <img src="assets/sprites/container.png" width="56" alt="Container" />     | [Container](assets/sprites/container.svg)         |            100,000 | 64 × 34        |                     94 |
|         <img src="assets/sprites/truck.png" width="56" alt="Truck" />         | [Truck](assets/sprites/truck.svg)                 |          1,000,000 | 80 × 42        |                    112 |
|     <img src="assets/sprites/warehouse.png" width="56" alt="Warehouse" />     | [Warehouse](assets/sprites/warehouse.svg)         |         10,000,000 | 80 × 56        |                    132 |
|    <img src="assets/sprites/cargo-ship.png" width="56" alt="Cargo ship" />    | [Cargo ship](assets/sprites/cargo-ship.svg)       |        100,000,000 | 100 × 48       |                    156 |

The guide (in `playground.blade.php`) uses descending denominations and shows only types with a positive remainder quotient. Example: 7,155 = 7 bins + 1 box + 5 bags + 5 bottles; 100 is one box, not a box plus every smaller type.

### Scaling

In `objects.manager.js`:

```text
sceneScale = min(1, max(0.85, width / 420), height / 250)
objectScale = visualSize / max(spriteWidth, spriteHeight) × sceneScale
```

The configured size is the longest sprite dimension before responsive scaling. Height can reduce the scene scale below 0.85.

## Object grouping

`groupObjects` (in `objects/grouping/grouping.js`) validates the input, then decomposes it into descending denominations (`grouping.exact.js`). When compression is needed, `grouping.multipliers.js` allocates one body per represented type, distributes remaining bodies by highest quantity/body ratio, and splits each quantity by quotient and remainder. Multipliers preserve the exact total.

### Body budgets

The initial limit is 32 bodies (or at least one per represented type). `denseSceneBudget` (in `core/playground.budget.js`) limits compressed scenes by area:

| Scene area in pixels | Base budget |
| -------------------- | ----------: |
| Below 100,000        |           8 |
| 100,000–169,999      |          12 |
| 170,000–259,999      |          16 |
| 260,000 and above    |          24 |

Actual budget = max(base budget, represented types). Responsive compression applies only if the initial grouping contains a multiplier greater than one; 24 is not a universal maximum.

- **7,155:** 7 × 1,000 + 1 × 100 + 5 × 10 + 5 × 1 = 18 bodies; no multiplier.
- **99, eight-body budget:** Four ten-value bodies and four single-value bodies, each type split into quantities 3 + 2 + 2 + 2. Total remains 99.

### Boundaries

- Zero produces no groups; negative, fractional, infinite or unsafe integers are rejected.
- Denominations must be distinct powers of ten; the smallest must divide the total.
- Invalid input returns `false` from the manager.
- Multiplier labels appear only when a body represents multiple objects.
- Tests cover `Number.MAX_SAFE_INTEGER`, not integers beyond it.

## Physics and rendering

The following settings live in `core/playground.config.js` (engine, boundaries and drag) and `physics/physics.config.js` (body properties).

| Setting                       |   Value |
| ----------------------------- | ------: |
| Sleeping                      | Enabled |
| Position iterations           |      10 |
| Velocity iterations           |       8 |
| Maximum pixel ratio           |     1.5 |
| Boundary thickness            |     100 |
| Boundary friction             |     0.6 |
| Boundary restitution          |    0.15 |
| Boundary tolerance            |       2 |
| Maximum speed                 |      24 |
| Escape restitution            |    0.25 |
| Drag stiffness                |     0.2 |
| Drag damping                  |    0.12 |
| Throw sampling window         |  100 ms |
| Minimum throw sample duration |    8 ms |
| Body friction                 |     0.6 |
| Static friction               |     0.8 |
| Air friction                  |   0.025 |
| Restitution                   |    0.05 |
| Density                       | 0.00065 |

Gravity uses Matter.js defaults.

| System           | Behaviour / implementation                                                                                                                                                                                                                                       |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Collision shapes | Convex hulls via `Vertices.hull` and `Bodies.fromVertices` in `physics.bodies.js`; sprite offsets compensate for centroid.                                                                                                                                       |
| Boundaries       | Four static walls; `afterUpdate` caps velocity and corrects escaped bodies, skipping sleeping/static bodies (`playground.boundaries.js`).                                                                                                                        |
| Spawn            | `objects.manager.js` shuffles groups and spreads them over a grid; positions jitter, rotation and initial velocity vary approximately ±0.25.                                                                                                                     |
| SVG / canvas     | Raw SVG templates, appearance mappings, cached SVG data URLs; completed images rendered with position/rotation and multiplier labels (`svg-assets.js`, `objects.renderer.js`).                                                                                   |
| Resize           | `ResizeObserver` ignores zero/unchanged dimensions; scales bodies and positions, rebuilding compressed scenes if budget changes (`playground.resize.js`, `objects.manager.js`).                                                                                  |
| Interaction      | Hover/tap shows info; drag constraint tracks recent samples and release applies capped throw velocity; cancel/blur releases drag (`playground.interactions.js`).                                                                                                 |
| Lifecycle        | `main.js` lazy-loads after activation, waits for dimensions, rejects stale imports, destroys on Livewire navigation and restores keyboard focus. `playground.js` connects subsystems; `playground.engine.js` starts/stops runner and renderer and clears engine. |

Spawn grid (`objects.manager.js`):

```text
columns = max(1, ceil(sqrt(total × width / height)))
rows = ceil(total / columns)
```

Performance measures: lazy loading, sleeping, image caching, pixel-ratio and velocity caps, adaptive budgets and conditional rebuilds. No measured frame-rate guarantee exists.

## Data flow

```mermaid
flowchart TD
    A[Recorded donation amounts] --> B[Sum user donations]
    B --> C[DonationImpact::bottlesForEuros]
    C --> D[Round euros × 53]
    D --> E[Calculate kg × 0.02]
    D --> F[Decompose into denominations]
    F --> G[Render guide and preview]
    G --> H[User starts playground]
    H --> I[Lazy-load Matter.js]
    I --> J[Group bodies within budget]
    J --> K[Create collision hulls and SVG images]
    K --> L[Physics and canvas rendering]
    L --> M[Hover, drag, tap]
    M --> N[Display configured information]
```

## Fun facts

The `fact` entries in `config/donation-impact.php` supply the guide and playground panel. The following is the current educational copy, not independently verified scientific evidence.

| Object        | Current educational copy                                                                                                                     |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| Bottle        | Plastic bottles are commonly found during shoreline cleanups. Removing them helps prevent them from breaking into smaller plastic fragments. |
| Small bag     | Floating plastic bags can resemble prey to marine animals. Keeping bags out of waterways reduces the risk of ingestion.                      |
| Cardboard box | Cardboard absorbs water and breaks apart over time. Boxes with plastic coatings or tape can leave plastic behind.                            |
| Wheelie bin   | Loose waste can escape bins during storms and travel through drains into rivers and the sea.                                                 |
| Car           | Tyres shed tiny particles as vehicles drive. Rain can carry these particles through stormwater systems into waterways.                       |
| Container     | Lost cargo containers can release large quantities of debris. Preventing losses helps keep that material out of the ocean.                   |
| Truck         | Large vehicles also shed tyre particles. Road runoff can transport them into rivers and coastal waters.                                      |
| Warehouse     | Warehouses often store goods on plastic pallets or in plastic wrapping. Securing packaging helps prevent litter from reaching waterways.     |
| Cargo ship    | Cargo ships carry goods across oceans. Lost containers and unsecured cargo can introduce debris into marine habitats.                        |

The guide buttons expose `data-fact`, `data-name` and `data-bottles`. `main.js` updates the information panel and `aria-pressed` on click, focus and hover. The empty state, guide headings, instructions and disclosure live in `playground.blade.php` and `playground-information.blade.php`; the donation preset tooltip is in `amount-step.blade.php`.

## Extension guide

### Add a sprite

1. Add an SVG under `resources/js/components/playground/assets/svg/`.
2. Import/register it in `objects.registry.js` with ID, dimensions and appearance mappings.
3. Add a distinct power-of-ten denomination, name, size and fact in `config/donation-impact.php`.
4. Add a matching collision outline to `physics.bodies.js`.
5. Add collision/grouping tests and verify the guide and responsive scene.

The SVG filename must match the object ID.

### Modify existing behaviour

- **Denomination or size:** update `config/donation-impact.php` and check grouping.
- **Conversion factors:** update the same configuration, then review `DonationImpact`, preset tooltips and tests. The impact test deliberately overrides configuration.
- **Fun fact:** edit the object's `fact` field.
- **Physics:** edit `playground.config.js` or `physics.config.js`; update hulls in `physics.bodies.js`.

## Tests

```bash
php artisan test --compact tests/Feature/Dashboard/DonationImpactTest.php
php artisan test --compact tests/Feature/Dashboard/PlaygroundWidgetTest.php
node --experimental-test-module-mocks --test tests/Unit/PlaygroundGrouping.test.mjs
```

The Node suite checks grouping, responsive budgets, invalid inputs and rotated collision hulls.

[Wiki home](https://github.com/toon-van-berkel/WaterDefender/wiki) · [Repository README](https://github.com/toon-van-berkel/WaterDefender#readme)
