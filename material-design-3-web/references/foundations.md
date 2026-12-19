# Shape, spacing, elevation, state layers, motion

## Shape

Corner rounding, tokens named `--md-sys-shape-corner-<size>`.

| Token | Value |
|---|---|
| `corner-none` | `0px` |
| `corner-extra-small` | `4px` |
| `corner-small` | `8px` |
| `corner-medium` | `12px` |
| `corner-large` | `16px` |
| `corner-extra-large` | `28px` |
| `corner-full` | `9999px` (pill / circular) |

Typical component usage: small components → `small`/`medium`; cards → `medium`/
`large`; sheets & large surfaces → `extra-large`; chips, buttons, avatars →
`full`.

```css
.card { border-radius: var(--md-sys-shape-corner-medium); }
.pill { border-radius: var(--md-sys-shape-corner-full); }
```

## Spacing

Material 3 uses a **4px baseline / 8px grid**. There is no formal CSS token set
for spacing in `@material/web`; use these values directly:

```
4, 8, 12, 16, 24, 32, 40, 48, 56, 64
```

Use `4/8/12` for compact controls and `16/24/32` for layout gutters and
card/section spacing. Align layout to the 8px grid for a "native" feel.

## Elevation

Elevation = **shadow** + **surface tint** (a low-opacity `primary` overlay).
Higher levels mean "closer to the viewer". `@material/web` exposes an
`<md-elevation>` element, but for custom CSS use shadow levels 0–5:

| Level | Shadow (approximate) |
|---|---|
| 1 | `0 1px 2px rgba(0,0,0,.3), 0 1px 3px 1px rgba(0,0,0,.15)` |
| 2 | `0 1px 2px rgba(0,0,0,.3), 0 2px 6px 2px rgba(0,0,0,.15)` |
| 3 | `0 1px 3px rgba(0,0,0,.3), 0 4px 8px 3px rgba(0,0,0,.15)` |
| 4 | `0 2px 3px rgba(0,0,0,.3), 0 6px 10px 4px rgba(0,0,0,.15)` |
| 5 | `0 4px 4px rgba(0,0,0,.3), 0 8px 12px 6px rgba(0,0,0,.15)` |

Surface tint: `background-color: var(--md-sys-color-surface-tint);` at ~5%
opacity, layered under the shadow.

In practice, prefer the **surface-container tone hierarchy** over heavy shadows
(flatter, more modern M3 look):

```
surface-container-lowest < low < surface-container < high < highest
```

## State layers

Interactive components show a translucent overlay (`on-<role>` color) for each
state. Opacity values (light theme; dark uses similar):

| State | Opacity |
|---|---|
| hover | `0.08` |
| focus | `0.12` |
| pressed | `0.12` |
| dragged | `0.16` |

```css
.btn:hover { background-image: linear-gradient(var(--md-sys-color-on-primary), var(--md-sys-color-on-primary)); }
```

For `@material/web` components these are handled automatically.

## Motion

Duration tokens (milliseconds) and easing tokens.

| Duration token | Value |
|---|---|
| `short1`–`short4` | `50 / 100 / 150 / 200` ms |
| `medium1`–`medium4` | `250 / 300 / 350 / 400` ms |
| `long1`–`long4` | `450 / 500 / 550 / 600` ms |
| `extra-long1`–`extra-long4` | `700 / 800 / 900 / 1000` ms |

| Easing token | cubic-bezier |
|---|---|
| `linear` | `cubic-bezier(0, 0, 1, 1)` |
| `standard` | `cubic-bezier(0.2, 0, 0, 1)` |
| `standard-accelerate` | `cubic-bezier(0.3, 0, 1, 1)` |
| `standard-decelerate` | `cubic-bezier(0, 0, 0, 1)` |
| `emphasized` | `cubic-bezier(0.2, 0, 0, 1)` |
| `emphasized-accelerate` | `cubic-bezier(0.3, 0, 0.8, 0.15)` |
| `emphasized-decelerate` | `cubic-bezier(0.05, 0.7, 0.1, 1)` |

Rules of thumb: `standard` for most UI changes, `emphasized` for large
transformations, `standard-decelerate` for entering, `standard-accelerate` for
leaving. Keep UI transitions at `short`/`medium` durations.
