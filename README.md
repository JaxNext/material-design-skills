# Material Design Skills

A repository of Agent Skills for building interfaces in **Google Material Design 3 (Material 3 / M3)** style, packaged as `.skill` files that can be installed into any agent that supports the [Agent Skills](https://agentskills.io/specification) format.

## Available Skills

### `material-design-3-web`

Build web pages in Material Design 3 style using the official design tokens and the `@material/web` component library. Framework-agnostic — works with plain HTML/CSS/JS or any framework.

- **Capabilities:**
  - Full M3 color scheme (light + dark) as `--md-sys-color-*` role tokens
  - Type scale (display / headline / title / body / label) as tokens and `.md-typescale-*` classes
  - Shape, spacing, elevation, state-layer and motion guidance
  - Component catalog for `@material/web` with correct import paths and tag names
  - Token-based recipes for surfaces the library does not ship (cards, app bars)
  - Drop-in baseline theme in `assets/theme.css`

- **Structure:**
  ```
  material-design-3-web/
  ├── SKILL.md                      # metadata + core instructions
  ├── references/
  │   ├── color.md                  # color roles, tokens, baseline light/dark values
  │   ├── typography.md             # typeface + type scale tokens and table
  │   ├── foundations.md            # shape, spacing, elevation, state layers, motion
  │   └── components.md             # @material/web component catalog and recipes
  ├── assets/
  │   └── theme.css                 # drop-in baseline theme (tokens + type classes)
  └── evals/
      └── evals.json                # evaluation cases
  ```

- **Notes on upstream status:** `@material/web` is in maintenance mode. The skill documents this, states that Material 3 Expressive is not implemented on web, and covers the fact that there is no `md-card` component.

## How to Use Skills

The skills in this repository follow the standard skill definition, so they work with any agent or CLI that supports it.

### Direct use

1. Provide the `SKILL.md` plus any `references/` or `assets/` files to your AI assistant.
2. Instruct the assistant to follow it, for example: "Please act according to the instructions in the `material-design-3-web/SKILL.md` file."

### Local build

Build `.skill` packages locally without waiting for the CI pipeline:

```bash
# Build the skill
./build-skills.sh material-design-3-web

# Build all skills
./build-skills.sh

# Show available skill names
./build-skills.sh --help
```

Output `<name>.skill` files are placed in the project root. These are the same zip-based packages the CI workflow produces and can be installed into any compatible tool.

### Download from Releases

For tools with native skill package management, install the pre-packaged `.skill` files from GitHub Releases:

1. **Download** the latest `.skill` file from the [Releases page](../../releases).
   *(The `.skill` files are built and published automatically via GitHub Actions on every push to `main`.)*
2. **Install** it using your tool's documentation, for example:
   ```bash
   <cli-command> skills install ./material-design-3-web.skill --scope workspace
   ```
3. **Reload** your agent session so the skill is picked up.

## Creating New Skills

1. Create a directory named after the skill (kebab-case, matching the `name` field).
2. Add `SKILL.md` with required frontmatter (`name`, `description`) and the instructions.
3. Add optional `scripts/`, `references/`, `assets/`, or `evals/` as needed.
4. Keep `SKILL.md` concise and move long material into `references/` so it is loaded on demand.
