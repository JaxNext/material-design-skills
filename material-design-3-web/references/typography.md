# Typography & type scale

Material 3 typography has two concepts:

- **Typeface** = `font-family` + weights (normal/medium/bold = `400/500/700`).
- **Type scale** = named roles combining `font-family`, `font-size`,
  `line-height`, `font-weight`, and `letter-spacing`.

## Typeface tokens

Set with `--md-ref-typeface-<name>`:

| Token | Meaning |
|---|---|
| `--md-ref-typeface-brand` | Brand face (headlines, key moments) |
| `--md-ref-typeface-plain` | Plain face (body, UI) |

The default face is **Roboto**. If you don't override it, load Roboto 400/500/700
or text will fall back inconsistently:

```html
<link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;500;700&display=swap" rel="stylesheet">
```

## Type scale tokens

Each role has `small`, `medium`, `large` sizes, and each size has four
properties: `font`, `size`, `line-height`, `weight`.

Token pattern: `--md-sys-typescale-<role>-<size>-<property>`.

Example:

```css
:root {
  --md-sys-typescale-body-medium-font: 'Roboto';
  --md-sys-typescale-body-medium-size: 0.875rem;   /* 14px */
  --md-sys-typescale-body-medium-line-height: 1.25rem; /* 20px */
  --md-sys-typescale-body-medium-weight: 400;
}
```

To change the face for a whole scale, set the `-font` token (or set
`--md-ref-typeface-brand` / `--md-ref-typeface-plain`, which map to every role).

## Baseline values (Roboto)

| Role | Size | Line-height | Weight | Letter-spacing |
|---|---|---|---|---|
| display-large | 57px | 64px | 400 | -0.25px |
| display-medium | 45px | 52px | 400 | 0 |
| display-small | 36px | 44px | 400 | 0 |
| headline-large | 32px | 40px | 400 | 0 |
| headline-medium | 28px | 36px | 400 | 0 |
| headline-small | 24px | 32px | 400 | 0 |
| title-large | 22px | 28px | 400 | 0 |
| title-medium | 16px | 24px | 500 | 0.15px |
| title-small | 14px | 20px | 500 | 0.1px |
| body-large | 16px | 24px | 400 | 0.5px |
| body-medium | 14px | 20px | 400 | 0.25px |
| body-small | 12px | 16px | 400 | 0.4px |
| label-large | 14px | 20px | 500 | 0.1px |
| label-medium | 12px | 16px | 500 | 0.5px |
| label-small | 11px | 16px | 500 | 0.5px |

## Applying

**With `@material/web`** — use the `.md-typescale-<role>-<size>` classes after
pushing the type-scale stylesheet:

```js
import { styles as typescaleStyles } from '@material/web/typography/md-typescale-styles.js';
document.adoptedStyleSheets.push(typescaleStyles.styleSheet);
```

```html
<h1 class="md-typescale-headline-large">Title</h1>
<p class="md-typescale-body-medium">Body text</p>
```

**Without the library** — `assets/theme.css` ships the same `.md-typescale-*`
classes as plain CSS; just link it.

**Role guidance:**
- Display / headline → page & section titles.
- Title → card titles, app bar, dialogs.
- Body → paragraphs, forms, descriptions.
- Label → buttons, inputs, tabs, badges, overlines.
