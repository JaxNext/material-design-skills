# Component catalog (`@material/web`)

Import only the variants you use: `@material/web/<component>/<variant>.js`.
The table lists the most common core components with tag names and import paths.

> **No `md-card` exists.** Build cards with custom CSS (surface-container +
> shape + elevation). See the card recipe at the bottom.

## Buttons

| Tag | Import |
|---|---|
| `<md-filled-button>` | `@material/web/button/filled-button.js` |
| `<md-filled-tonal-button>` | `@material/web/button/filled-tonal-button.js` |
| `<md-outlined-button>` | `@material/web/button/outlined-button.js` |
| `<md-text-button>` | `@material/web/button/text-button.js` |
| `<md-elevated-button>` | `@material/web/button/elevated-button.js` |
| `<md-tonal-button>` | `@material/web/button/tonal-button.js` |

```html
<md-filled-button type="submit">Save</md-filled-button>
<md-outlined-button>Cancel</md-outlined-button>
<md-text-button>Learn more</md-text-button>
```

## Text fields

| Tag | Import |
|---|---|
| `<md-filled-text-field>` | `@material/web/textfield/filled-text-field.js` |
| `<md-outlined-text-field>` | `@material/web/textfield/outlined-text-field.js` |

```html
<md-outlined-text-field label="Email" type="email" supporting-text="We'll never share it."></md-outlined-text-field>
<md-filled-text-field label="Message" type="textarea" rows="3"></md-filled-text-field>
```

## Selection controls

| Tag | Import |
|---|---|
| `<md-checkbox>` | `@material/web/checkbox/checkbox.js` |
| `<md-radio>` | `@material/web/radio/radio.js` |
| `<md-switch>` | `@material/web/switch/switch.js` |

```html
<label><md-checkbox checked></md-checkbox> Accept terms</label>
<md-radio name="plan" value="free" checked></md-radio>
<md-switch selected></md-switch>
```

## Chips

| Tag | Import |
|---|---|
| `<md-chip-set>` | `@material/web/chips/chip-set.js` |
| `<md-assist-chip>` | `@material/web/chips/assist-chip.js` |
| `<md-filter-chip>` | `@material/web/chips/filter-chip.js` |
| `<md-input-chip>` | `@material/web/chips/input-chip.js` |
| `<md-suggestion-chip>` | `@material/web/chips/suggestion-chip.js` |

```html
<md-chip-set>
  <md-filter-chip label="Design" selected></md-filter-chip>
  <md-filter-chip label="Engineering"></md-filter-chip>
</md-chip-set>
```

## Navigation & lists

| Tag | Import |
|---|---|
| `<md-list>` / `<md-list-item>` | `@material/web/list/list.js`, `@material/web/list/list-item.js` |
| `<md-tabs>` | `@material/web/tabs/tabs.js` |
| `<md-primary-tab>` | `@material/web/tabs/primary-tab.js` |
| `<md-secondary-tab>` | `@material/web/tabs/secondary-tab.js` |
| `<md-menu>` / `<md-menu-item>` | `@material/web/menu/menu.js`, `@material/web/menu/menu-item.js` |
| `<md-divider>` | `@material/web/divider/divider.js` |

> A top **app bar / navigation bar / navigation drawer** is not a single
> component — compose it from `surface-container`, an `md-icon-button`, type
> tokens, and `md-tabs` or an `md-list` (see recipe below).

## Overlays & feedback

| Tag | Import |
|---|---|
| `<md-dialog>` | `@material/web/dialog/dialog.js` |
| `<md-linear-progress>` | `@material/web/progress/linear-progress.js` |
| `<md-circular-progress>` | `@material/web/progress/circular-progress.js` |
| `<md-slider>` | `@material/web/slider/slider.js` |
| `<md-select>` / `<md-outlined-select>` | `@material/web/select/outlined-select.js`, `@material/web/select/filled-select.js` |

## Icons & FABs

| Tag | Import |
|---|---|
| `<md-icon>` | `@material/web/icon/icon.js` |
| `<md-icon-button>` | `@material/web/iconbutton/icon-button.js` |
| `<md-filled-icon-button>` | `@material/web/iconbutton/filled-icon-button.js` |
| `<md-tonal-icon-button>` | `@material/web/iconbutton/tonal-icon-button.js` |
| `<md-outlined-icon-button>` | `@material/web/iconbutton/outlined-icon-button.js` |
| `<md-fab>` | `@material/web/fab/fab.js` |

```html
<md-icon>favorite</md-icon>
<md-icon-button><md-icon>menu</md-icon></md-icon-button>
<md-fab size="large"><md-icon>add</md-icon></md-fab>
```

`<md-icon>` shows a Material Symbols name (or `slot` for SVG). Register Material
Symbols font in your HTML `<head>`.

## Recipes (build with tokens, not a component)

**Card:**

```html
<div class="md-card">
  <h3 class="md-typescale-title-large">Card title</h3>
  <p class="md-typescale-body-medium">Supporting text.</p>
</div>
```

```css
.md-card {
  background: var(--md-sys-color-surface-container);
  color: var(--md-sys-color-on-surface);
  border-radius: var(--md-sys-shape-corner-medium);
  padding: 16px;
}
```

**App bar / top bar:**

```html
<header class="md-app-bar">
  <md-icon-button><md-icon>menu</md-icon></md-icon-button>
  <span class="md-typescale-title-large">App</span>
</header>
```

```css
.md-app-bar {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 8px 12px;
  background: var(--md-sys-color-surface);
  color: var(--md-sys-color-on-surface);
}
```
