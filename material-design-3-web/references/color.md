# Color system & tokens

Material 3 color is driven by a **color scheme**: five *key colors* (primary,
secondary, tertiary, error, neutral) are expanded into *tonal palettes* and
assigned to **roles** that map onto components. Roles exist in pairs: a
`<role>` color and its `on-<role>` content color, guaranteeing accessible
contrast.

## Token naming

Tokens are CSS custom properties named `--md-sys-color-<role>`. Every role has a
matching `--md-sys-color-on-<role>` for content (text/icons) placed on it.

| Key color | Role tokens |
|---|---|
| Primary | `primary`, `on-primary`, `primary-container`, `on-primary-container` |
| Secondary | `secondary`, `on-secondary`, `secondary-container`, `on-secondary-container` |
| Tertiary | `tertiary`, `on-tertiary`, `tertiary-container`, `on-tertiary-container` |
| Error | `error`, `on-error`, `error-container`, `on-error-container` |
| Neutral | `background`, `on-background`, `surface`, `on-surface`, `surface-variant`, `on-surface-variant`, `surface-container-lowest`, `surface-container-low`, `surface-container`, `surface-container-high`, `surface-container-highest`, `outline`, `outline-variant`, `inverse-surface`, `inverse-on-surface`, `inverse-primary`, `shadow`, `scrim`, `surface-tint` |

Notes:
- The surface-container hierarchy (`lowest` → `highest`) expresses elevation via
  *tone*, not shadow. Use it for cards, sheets, and navigation.
- `inverse-*` roles are for content placed on the inverse of the background
  (e.g. a snackbar or footer on a dark-on-light inversion).
- `surface-tint` is overlaid at low opacity to tint elevated surfaces with the
  primary color (see elevation in `foundations.md`).

## Baseline scheme (Material purple)

The default scheme shipped by `@material/web` when no tokens are set. Values are
also in `assets/theme.css`.

### Light

| Role | Value | on-role | Value |
|---|---|---|---|
| primary | `#6750A4` | on-primary | `#FFFFFF` |
| primary-container | `#EADDFF` | on-primary-container | `#21005D` |
| secondary | `#625B71` | on-secondary | `#FFFFFF` |
| secondary-container | `#E8DEF8` | on-secondary-container | `#1D192B` |
| tertiary | `#7D5260` | on-tertiary | `#FFFFFF` |
| tertiary-container | `#FFD8E4` | on-tertiary-container | `#31111D` |
| error | `#B3261E` | on-error | `#FFFFFF` |
| error-container | `#F9DEDC` | on-error-container | `#410E0B` |
| background | `#FEF7FF` | on-background | `#1D1B20` |
| surface | `#FEF7FF` | on-surface | `#1D1B20` |
| surface-variant | `#E7E0EC` | on-surface-variant | `#49454F` |
| outline | `#79747E` | outline-variant | `#CAC4D0` |
| inverse-surface | `#322F35` | inverse-on-surface | `#F5EFF7` |
| inverse-primary | `#D0BCFF` | shadow / scrim | `#000000` |

### Dark

| Role | Value | on-role | Value |
|---|---|---|---|
| primary | `#D0BCFF` | on-primary | `#381E72` |
| primary-container | `#4F378B` | on-primary-container | `#EADDFF` |
| secondary | `#CCC2DC` | on-secondary | `#332D41` |
| secondary-container | `#4A4458` | on-secondary-container | `#E8DEF8` |
| tertiary | `#EFB8C8` | on-tertiary | `#492532` |
| tertiary-container | `#633B48` | on-tertiary-container | `#FFD8E4` |
| error | `#F2B8B5` | on-error | `#601410` |
| error-container | `#8C1D18` | on-error-container | `#F9DEDC` |
| background | `#141218` | on-background | `#E6E0E9` |
| surface | `#141218` | on-surface | `#E6E0E9` |
| surface-variant | `#49454F` | on-surface-variant | `#CAC4D0` |
| outline | `#938F99` | outline-variant | `#49454F` |
| inverse-surface | `#E6E0E9` | inverse-on-surface | `#322F35` |
| inverse-primary | `#6750A4` | shadow / scrim | `#000000` |

Surface-container values (both schemes) are tonal variations of `surface`/`background`;
use the ones in `assets/theme.css` if you need exact numbers.

## Usage

```css
:root {
  --md-sys-color-primary: #006A6A;
  --md-sys-color-on-primary: #FFFFFF;
  /* ... */
}

/* Custom surface */
.card {
  background: var(--md-sys-color-surface-container);
  color: var(--md-sys-color-on-surface);
}

/* Button-like accent */
.accent {
  background: var(--md-sys-color-primary);
  color: var(--md-sys-color-on-primary);
}
```

## Generating a custom scheme

- **Material Theme Builder** (Figma plugin or web) — generate a full light/dark
  scheme from a brand seed color.
- **`@material/material-color-utilities`** (npm) — generate schemes at runtime
  in JS (`themeFromSourceColor(seed)`).

Prefer generated schemes for brand work; the baseline purple is only a safe
default.
