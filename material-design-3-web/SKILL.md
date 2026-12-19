---
name: material-design-3-web
description: Build web pages in Google Material Design 3 (M3) style using the official design tokens (color roles, typography, shape, spacing, elevation, state layers, motion) and the @material/web component library. Use when the user asks for a Material Design 3 / Material 3 / M3 styled UI, wants Material components (buttons, text fields, cards, navigation, dialogs, etc.), or needs to theme an app with M3 color and typography tokens.
license: Apache-2.0
compatibility: Framework-agnostic (plain HTML/CSS/JS or any framework). For @material/web components, requires npm + node, or an import-map CDN (esm.run) for prototyping. Internet access needed to load the Roboto font and (optionally) CDN modules.
metadata:
  author: agent-generated
  version: "1.0"
  source: "https://m3.material.io/develop/web"
---

# Material Design 3 (Web)

Build Material 3 styled interfaces that look consistent and native to Google's
design system. Material 3 is a *design system*, not just a component kit: the
"style" comes from a set of **design tokens** (color roles, type scale, shape,
spacing, elevation, state layers, motion) plus a **component library**.

> **Important status note:** Google's Material Web component library
> (`@material/web`) is currently in **maintenance mode** — it still works and is
> the official web implementation, but it is no longer receiving feature
> updates, and Material 3 Expressive is not implemented on web. Treat it as a
> stable-but-frozen foundation.

## When to use

- User asks for "Material 3", "Material Design 3", "M3", or a "Google-style" UI.
- User wants Material components: buttons, text fields, checkboxes, chips,
  dialogs, navigation drawers/bars, lists, menus, tabs, progress, sliders, etc.
- User wants to theme an app with M3 color/typography, or add dark mode.

## Two ways to build — choose first

1. **Standard components → use `@material/web`.** When the user needs ordinary
   controls (buttons, inputs, chips, dialogs, menus, tabs...), use the official
   web components. They ship accessibility, focus, ripple, and state layers for
   free. See [references/components.md](references/components.md).

2. **Custom surfaces / brand styling → use design tokens directly.** When the
   user needs cards, custom containers, navigation bars, or anything the library
   does not provide (there is **no** `md-card` in `@material/web`), build it
   with plain HTML/CSS using the tokens in [references/color.md](references/color.md),
   [references/typography.md](references/typography.md), and
   [references/foundations.md](references/foundations.md).

A drop-in baseline theme (all tokens + type-scale classes, light & dark) is
provided in [assets/theme.css](assets/theme.css). Use it for plain-CSS builds
or as a starting point for custom themes.

## Quick start

**Prototype (CDN, no build):**

```html
<head>
  <link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;500;700&display=swap" rel="stylesheet">
  <script type="importmap">
    {
      "imports": { "@material/web/": "https://esm.run/@material/web/" }
    }
  </script>
  <script type="module">
    import '@material/web/all.js';
    import { styles as typescaleStyles } from '@material/web/typography/md-typescale-styles.js';
    document.adoptedStyleSheets.push(typescaleStyles.styleSheet);
  </script>
</head>
<body>
  <h1 class="md-typescale-display-medium">Hello Material!</h1>
  <md-outlined-text-field label="Name"></md-outlined-text-field>
  <md-filled-button>Submit</md-filled-button>
</body>
```

**Production (npm):**

```bash
npm install @material/web
```

```js
// Import only the component variants you use (keeps bundle small).
import '@material/web/button/filled-button.js';
import '@material/web/button/outlined-button.js';
import '@material/web/textfield/outlined-text-field.js';
import '@material/web/checkbox/checkbox.js';
```

Then use the corresponding custom-element tags in HTML. See
[references/components.md](references/components.md) for the full tag/import map.

## Core workflow

1. **Theme first.** Decide the color scheme (default Material purple baseline is
   fine to start). Either include [assets/theme.css](assets/theme.css) or set
   `--md-sys-color-*` tokens yourself. See [references/color.md](references/color.md).
2. **Type.** Set the Roboto font (or your brand font) and use the type-scale
   tokens/classes for hierarchy. See [references/typography.md](references/typography.md).
3. **Layout & spacing.** Use the 4px grid and surface-container hierarchy for
   surfaces. See [references/foundations.md](references/foundations.md).
4. **Components.** Use `@material/web` components where they exist; build cards
   and custom surfaces with tokens.

## Key rules

- Import **component-specific** files (`@material/web/button/filled-button.js`),
  not the whole library, in production. Use `@material/web/all.js` only for
  prototyping.
- Always load **Roboto (400/500/700)** if you do not override the typeface, or
  the default typography will render inconsistently.
- Use **`--md-sys-color-on-*`** for text/icons placed on a colored role, to
  guarantee accessible contrast.
- **Dark mode**: Material Web components respond to the `color-scheme` CSS
  property. Add `:root { color-scheme: light; }` and
  `@media (prefers-color-scheme: dark) { :root { color-scheme: dark; ... } }`
  and define the dark `--md-sys-color-*` values (see `assets/theme.css`).
- There is **no `md-card`**. Cards = a container with
  `--md-sys-color-surface-container` (or low/high variant) background, an
  elevation/outline, and `--md-sys-shape-corner-medium` radius.

## References

- [Color system & tokens](references/color.md)
- [Typography & type scale](references/typography.md)
- [Shape, spacing, elevation, state layers, motion](references/foundations.md)
- [Component catalog & usage](references/components.md)
- [Baseline theme (tokens + type classes)](assets/theme.css)

## Validation

Validate the skill format with the reference validator:

```bash
skills-ref validate .
```

Behavioral expectations for this skill live in [evals/evals.json](evals/evals.json).
