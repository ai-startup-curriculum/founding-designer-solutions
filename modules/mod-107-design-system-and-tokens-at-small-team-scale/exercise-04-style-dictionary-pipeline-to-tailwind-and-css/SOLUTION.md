# exercise-04: Style Dictionary Pipeline to Tailwind and CSS — Reference Solution

> Module: `mod-107-design-system-and-tokens-at-small-team-scale`
> Exercise: Configure a Style Dictionary build that consumes the DTCG `tokens.json` from exercise-03 and emits (a) CSS custom properties with light/dark theming and (b) a Tailwind preset.

---

## 1. Solution overview

Style Dictionary is a build-time transformer: it reads token source files (JSON in the W3C DTCG shape or Style Dictionary's own shape), applies transforms, and writes platform-specific output (CSS, Sass, JavaScript, Swift, Kotlin, etc.). For a small team, the right pipeline does three things:

1. **Consumes the DTCG `tokens.json` from exercise-03 verbatim.** No reshaping step. Rename the source file, rename the pipeline.
2. **Emits CSS custom properties under `:root` (light) and `[data-theme="dark"]` (dark).** Components read `var(--color-bg-surface)`, not raw values.
3. **Emits a Tailwind preset so Tailwind utility classes (`bg-surface`, `text-primary`, `rounded-md`) resolve to the same CSS variables.** No duplicated color scale.

This gives a single source: edit `tokens.json`, run `npm run tokens`, commit the generated `build/` artifacts — components (Tailwind utilities, CSS modules, raw CSS) all shift at once.

Style Dictionary v4+ is assumed below; v4 is the line that added native W3C DTCG `$value`/`$type` parsing. (Confirm the exact minor against the current release on install — <https://styledictionary.com/>.)

---

## 2. Worked answer or implementation

### 2.1 Repo layout

```
design-tokens/
  tokens.json                  # DTCG primitives + semantic (light)
  semantic.dark.json           # DTCG semantic overrides for dark mode
  config.js                    # Style Dictionary config
  package.json                 # scripts: build:tokens
  build/                       # generated artifacts (gitignored or committed, see note)
    css/
      tokens.css               # :root + [data-theme="dark"]
    tailwind/
      preset.cjs               # Tailwind preset
    js/
      tokens.js                # optional: JS object export
```

Commit the generated `build/` folder for small teams: PR reviewers can see the actual diff of the output alongside the token change. Larger teams typically gitignore `build/` and generate on install.

### 2.2 `package.json`

```json
{
  "name": "@lumen/design-tokens",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "build:tokens": "node ./config.js",
    "lint:tokens": "node ./scripts/check-aliases.js"
  },
  "devDependencies": {
    "style-dictionary": "^4.0.0"
  }
}
```

### 2.3 `config.js` — the build

```js
// design-tokens/config.js
import StyleDictionary from 'style-dictionary';
import { registerTransforms } from './transforms.js';

registerTransforms(StyleDictionary);

// Light build: reads tokens.json only.
const lightSD = new StyleDictionary({
  source: ['tokens.json'],
  log: { warnings: 'warn', verbosity: 'default' },
  platforms: {
    cssLight: {
      transformGroup: 'css',
      transforms: ['name/kebab', 'ts/size/px', 'color/css'],
      buildPath: 'build/css/',
      files: [{
        destination: 'tokens.light.css',
        format: 'css/variables',
        options: { selector: ':root', outputReferences: true }
      }]
    },
    tailwind: {
      transformGroup: 'js',
      transforms: ['name/kebab', 'ts/size/px', 'color/hex'],
      buildPath: 'build/tailwind/',
      files: [{
        destination: 'preset.cjs',
        format: 'tailwind/preset'
      }]
    },
    js: {
      transformGroup: 'js',
      transforms: ['name/camel', 'ts/size/px', 'color/hex'],
      buildPath: 'build/js/',
      files: [{
        destination: 'tokens.js',
        format: 'javascript/es6'
      }]
    }
  }
});

// Dark build: overrides semantic values; primitives inherit from tokens.json.
const darkSD = new StyleDictionary({
  source: ['tokens.json', 'semantic.dark.json'],
  log: { warnings: 'warn' },
  platforms: {
    cssDark: {
      transformGroup: 'css',
      transforms: ['name/kebab', 'ts/size/px', 'color/css'],
      buildPath: 'build/css/',
      files: [{
        destination: 'tokens.dark.css',
        format: 'css/variables',
        options: { selector: '[data-theme="dark"]', outputReferences: true }
      }]
    }
  }
});

await lightSD.buildAllPlatforms();
await darkSD.buildAllPlatforms();

// Concatenate light + dark into one tokens.css for simpler consumption.
import { readFileSync, writeFileSync } from 'node:fs';
const light = readFileSync('build/css/tokens.light.css', 'utf8');
const dark  = readFileSync('build/css/tokens.dark.css',  'utf8');
writeFileSync('build/css/tokens.css', `${light}\n${dark}\n`);
```

Notes:

- `outputReferences: true` preserves alias references in the output — a CSS variable that aliases another CSS variable stays that way, so theme switching cascades.
- `selector: '[data-theme="dark"]'` emits dark values under that attribute selector, matching the JS runtime that flips `document.documentElement.dataset.theme`.
- Tailwind preset is a separate file format (defined below). Kebab name transform means token `semantic.color.bg.surface` becomes `semantic-color-bg-surface`; the Tailwind formatter re-shapes that into the nested theme object Tailwind expects.

### 2.4 `transforms.js` — custom format for the Tailwind preset

Style Dictionary ships CSS, Sass, and JS formatters. Tailwind needs a bespoke formatter that writes a CommonJS preset with `theme.extend.colors`, `theme.spacing`, `theme.borderRadius`, `theme.fontSize`, `theme.fontFamily`, `theme.fontWeight`, `theme.boxShadow` — all pointing at CSS variables.

```js
// design-tokens/transforms.js
export function registerTransforms(StyleDictionary) {
  StyleDictionary.registerFormat({
    name: 'tailwind/preset',
    format: ({ dictionary }) => {
      const byPath = (prefix) =>
        dictionary.allTokens
          .filter(t => t.path.join('.').startsWith(prefix))
          .reduce((acc, t) => {
            // Convert "semantic.color.bg.surface" → "bg.surface" and nest.
            const rel = t.path.slice(prefix.split('.').length);
            let node = acc;
            rel.slice(0, -1).forEach(seg => {
              node[seg] ??= {};
              node = node[seg];
            });
            // Every leaf points to a CSS variable so theme switch is live.
            const cssVarName = `--${t.path.join('-')}`;
            node[rel[rel.length - 1]] = `var(${cssVarName})`;
            return acc;
          }, {});

      const preset = {
        theme: {
          extend: {
            colors:       byPath('semantic.color'),
            spacing:      byPath('semantic.space.inset'),
            borderRadius: byPath('semantic.radius'),
            fontFamily:   byPath('font.family'),
            fontSize:     byPath('font.size'),
            fontWeight:   byPath('font.weight'),
            boxShadow:    byPath('semantic.shadow'),
          }
        }
      };

      return `// Generated by style-dictionary. Do not edit by hand.\nmodule.exports = ${JSON.stringify(preset, null, 2)};\n`;
    }
  });
}
```

Trade-off: `byPath` is a quick shape-and-nest helper. A more thorough implementation handles DTCG composite types (`typography`, `shadow`) explicitly — see Style Dictionary v4 parsers documentation for the current composite-token output shape, since the exact serialized form continues to evolve. In particular, a DTCG `typography` token bundles `fontFamily`, `fontSize`, `fontWeight`, `lineHeight`, and `letterSpacing` into one value, whereas Tailwind's `fontSize` theme key expects either a string or a `[size, { lineHeight, fontWeight }]` tuple — so adopting composites typically requires a bespoke format that splits the DTCG object into Tailwind's tuple shape.

### 2.5 Example outputs

#### `build/css/tokens.css` (abbreviated)

```css
/* Generated by style-dictionary. Do not edit by hand. */
:root {
  /* primitives */
  --color-gray-50:  #F8FAFC;
  --color-gray-900: #0F172A;
  --color-blue-600: #2563EB;
  --space-1:        4px;
  --space-4:        16px;
  --radius-md:      8px;

  /* semantics (aliases preserved) */
  --semantic-color-bg-surface:        var(--color-gray-50);
  --semantic-color-bg-surface-hover:  var(--color-gray-100);
  --semantic-color-text-primary:      var(--color-gray-900);
  --semantic-color-border-focus-ring: var(--color-blue-600);
  --semantic-space-inset-md:          var(--space-3);
  --semantic-radius-control:          var(--radius-md);
}

[data-theme="dark"] {
  --semantic-color-bg-surface:       var(--color-gray-900);
  --semantic-color-bg-surface-hover: var(--color-gray-800);
  --semantic-color-text-primary:     var(--color-gray-50);
  --semantic-color-border-default:   var(--color-gray-700);
}
```

#### `build/tailwind/preset.cjs` (abbreviated)

```js
// Generated by style-dictionary. Do not edit by hand.
module.exports = {
  theme: {
    extend: {
      colors: {
        bg: {
          surface:        "var(--semantic-color-bg-surface)",
          "surface-hover":"var(--semantic-color-bg-surface-hover)"
        },
        text: {
          primary:        "var(--semantic-color-text-primary)",
          muted:          "var(--semantic-color-text-muted)"
        },
        border: {
          default:        "var(--semantic-color-border-default)",
          "focus-ring":   "var(--semantic-color-border-focus-ring)"
        }
      },
      spacing: {
        xs: "var(--semantic-space-inset-xs)",
        sm: "var(--semantic-space-inset-sm)",
        md: "var(--semantic-space-inset-md)",
        lg: "var(--semantic-space-inset-lg)"
      },
      borderRadius: {
        control: "var(--semantic-radius-control)",
        surface: "var(--semantic-radius-surface)",
        pill:    "var(--semantic-radius-pill)"
      }
    }
  }
};
```

#### App `tailwind.config.js`

```js
module.exports = {
  presets: [require('@lumen/design-tokens/build/tailwind/preset.cjs')],
  content: ['./src/**/*.{ts,tsx}'],
};
```

#### App `globals.css`

```css
@import "@lumen/design-tokens/build/css/tokens.css";
@tailwind base;
@tailwind components;
@tailwind utilities;
```

### 2.6 Theme switching at runtime

```ts
// src/lib/theme.ts
export function setTheme(theme: 'light' | 'dark') {
  const root = document.documentElement;
  if (theme === 'dark') root.dataset.theme = 'dark';
  else delete root.dataset.theme;
  try { localStorage.setItem('theme', theme); } catch {}
}
```

Because the Tailwind preset resolves utility classes to CSS variables, and `tokens.css` redefines those variables under `[data-theme="dark"]`, every utility-class usage flips in one place. No `dark:` prefix explosion, no per-component override.

### 2.7 Validation scripts

```js
// design-tokens/scripts/check-aliases.js
import fs from 'node:fs';

const tokens = JSON.parse(fs.readFileSync('tokens.json', 'utf8'));

function walk(obj, path = [], out = {}) {
  if (obj && typeof obj === 'object' && '$value' in obj) {
    out[path.join('.')] = obj.$value;
    return out;
  }
  for (const k of Object.keys(obj)) {
    if (k.startsWith('$')) continue;
    walk(obj[k], [...path, k], out);
  }
  return out;
}

const flat = walk(tokens);
const deadAliases = [];

for (const [p, v] of Object.entries(flat)) {
  if (typeof v !== 'string') continue;
  const m = v.match(/\{([^}]+)\}/);
  if (!m) continue;
  if (!(m[1] in flat)) deadAliases.push([p, m[1]]);
}

if (deadAliases.length) {
  console.error('Dead alias references:');
  for (const [p, ref] of deadAliases) console.error(`  ${p} → {${ref}}`);
  process.exit(1);
}
console.log('OK: no dead aliases.');
```

Run `npm run lint:tokens` in pre-commit. This is a one-screen script that catches the single most common tokens-file bug.

---

## 3. Validation steps

A reviewer can validate a submitted pipeline in ~15 minutes:

1. **Clean install.** `npm ci` succeeds. Style Dictionary pinned at a major version.
2. **Fresh build.** `rm -rf build && npm run build:tokens` succeeds, prints no warnings about missing references.
3. **Output presence.** `build/css/tokens.css` exists. `build/tailwind/preset.cjs` exists.
4. **Light CSS correctness.** `grep "^:root" build/css/tokens.css` returns a block that contains all semantic variables. Every variable value is either a literal (for primitives) or a `var(...)` (for semantics).
5. **Dark CSS correctness.** `grep '^\[data-theme="dark"\]' build/css/tokens.css` returns a block with only the overrides (not every variable re-declared).
6. **Tailwind preset shape.** `require('./build/tailwind/preset.cjs').theme.extend.colors.bg.surface` returns a string that begins with `var(--`.
7. **Runtime theme switch.** In the app, `document.documentElement.dataset.theme = 'dark'`. Inspect `getComputedStyle(document.body).getPropertyValue('--semantic-color-bg-surface')`. It changed. No component code changed.
8. **No raw palette leaking.** `grep -r "#[0-9A-Fa-f]{6}" src/components/` returns zero results (or the component carries an inline comment explaining why).
9. **Alias linter.** `npm run lint:tokens` exits 0.
10. **Diff review.** Change `tokens.json` (bump `space.4` from 16px to 15px). Re-run build. The CSS and Tailwind preset diffs are small, legible, and reviewable without reading JSON.

---

## 4. Rubric or review checklist

Scored 0 / 1 / 2. Starred (★) criteria are must-pass.

| # | Criterion | Score (0/1/2) |
|---|---|---|
| ★1 | **Pipeline runs** — `npm run build:tokens` succeeds on clean install | |
| ★2 | **Single source** — `tokens.json` (and dark overrides) only; no hand-edited build outputs | |
| ★3 | **CSS variables emitted** with light `:root` + dark `[data-theme="dark"]` | |
| ★4 | **Tailwind preset** resolves to CSS variables, not literal hex | |
| 5 | **`outputReferences: true`** so semantic CSS vars alias primitive CSS vars | |
| 6 | **Dark overrides** are patches, not duplicated primitives | |
| ★7 | **Alias linter** exists and blocks commits with dead references | |
| 8 | **Theme switch** at runtime flips all tokens with no component change | |
| 9 | **Repo hygiene** — generated files are either committed deliberately or built in CI; the choice is documented | |
| 10 | **Composite-token handling** — `typography`/`shadow` are either mapped explicitly or flagged with a `needs-research` marker for future work | |

Scoring: 0 on any ★ → fail. Otherwise 16–20 pass, 12–15 revise, ≤ 11 rework.

---

## 5. Common mistakes

1. **Hand-editing `build/` output.** Any manual fix to a generated file is overwritten on the next build and introduces drift. Fix: change `tokens.json`, rebuild.
2. **Dropping `outputReferences`.** Without it, semantic CSS variables are resolved to their primitive values at build time, and dark-mode switches stop cascading because the alias chain is lost.
3. **Full re-emit of all variables under `[data-theme="dark"]`.** The dark block should contain only overrides. Re-emitting everything doubles the stylesheet and forces every rename to touch two blocks.
4. **Duplicating the color palette in `tailwind.config.js`.** Tailwind now has a preset generated from tokens; a sibling `tailwind.config.js` that *also* declares colors silently wins or loses depending on order and produces designer-vs-engineer-mismatch bugs. Fix: preset is the only color source.
5. **Skipping the alias linter.** Dead references fail silently in some pipeline modes (they emit the literal string `{semantic.color.bg.surface}` as a CSS value). The one-screen linter above costs a Friday afternoon once and catches every future break.
6. **Mixing DTCG source and Style Dictionary native source.** Pick one shape. Style Dictionary v4+ handles DTCG natively; stick there to keep the source portable across tools.
7. **Not pinning Style Dictionary.** Minor-version bumps can change parser behavior for composite tokens. Pin, review changelog, upgrade deliberately.
8. **Running the pipeline only in CI.** Designers who edit `tokens.json` locally need to see the diff before they commit. Fix: `npm run build:tokens` is the designer's local workflow too, not an engineer-only step.
9. **Treating the Tailwind preset as read-only forever.** Composite tokens, utility class names, and Tailwind's own `theme` structure evolve. Revisit the preset formatter yearly or when upgrading Tailwind major versions.
10. **Ignoring the token provenance in generated CSS.** Each generated section should carry a comment pointing back to the source token path. Reviewers reading `tokens.css` need to find the source in `tokens.json` in one click. Style Dictionary's default comments are usually enough; do not strip them.

---

## 6. References

### Official standards and specifications

- **W3C Design Tokens Community Group — format specification.** Source format consumed by this pipeline. <https://tr.designtokens.org/format/>
- **WCAG 2.2** — pipeline outputs are design-system plumbing for shipping accessible UI; SC 1.4.3 (contrast) and SC 1.4.11 (non-text contrast) govern whether a dark-mode override is acceptable. <https://www.w3.org/TR/WCAG22/>

### Project documentation

- **Style Dictionary (Amazon, open source).** Transforms, formats, parsers, custom format registration — authoritative for the API used in `config.js` / `transforms.js`. <https://styledictionary.com/>
- **Tailwind CSS — presets.** Authoritative for the preset shape consumed in `tailwind.config.js`. <https://tailwindcss.com/docs/presets>
- **MDN — CSS Custom Properties (Variables).** Authoritative on `:root`, attribute selectors, and `var(--...)`. <https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties>

### Relationship to AI-RMF / OWASP / ATLAS

- **NIST AI Risk Management Framework (AI RMF 1.0)** — GOVERN 4.1 (accountability roles) is satisfied when the pipeline is reproducible, versioned, and reviewed on diff: changes to design tokens have the same reviewability as code. <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** and **MITRE ATLAS** — not directly load-bearing for the Style Dictionary pipeline, but relevant to the design-system scope because any AI-specific token (AI streaming cursor, citation chip color) is emitted through this same pipeline and therefore inherits its auditability guarantees. <https://owasp.org/www-project-machine-learning-security-top-10/> <https://atlas.mitre.org/>

### Local exercise context

- Style Dictionary v4 API syntax (ESM `new StyleDictionary({...}).buildAllPlatforms()`) is used in snippets above. If adopting v3 or an older major version, the shape differs; check the current Style Dictionary docs on install.
- The 10-screen `check-aliases.js` script is a minimal practitioner script; production pipelines often extend it with cycle detection, orphan detection (semantic token never consumed), and contrast verification against WCAG thresholds.
