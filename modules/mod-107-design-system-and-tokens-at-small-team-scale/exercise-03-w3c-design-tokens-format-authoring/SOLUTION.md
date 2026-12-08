# exercise-03: W3C Design Tokens Format Authoring — Reference Solution

> Module: `mod-107-design-system-and-tokens-at-small-team-scale`
> Exercise: Author a design tokens file in the W3C Design Tokens Community Group (DTCG) format, covering raw primitives, semantic tokens with aliases, and typography / shadow composite tokens.

---

## 1. Solution overview

The W3C Design Tokens Community Group (DTCG) format is a JSON-based specification for exchanging design tokens between tools (Figma, Style Dictionary, native build systems). A token is a `{ "$value": ..., "$type": ... }` leaf. Groups are nested objects. Aliases reference other tokens with `{dot.path}` syntax inside `$value`. Metadata lives on `$description`, `$extensions`, and group-level `$type`.

For a founding designer, writing tokens in DTCG format — even before any tool consumes them — means:

- **Portability.** The same file feeds Style Dictionary (exercise-04), Figma Variables import plugins, and native iOS/Android pipelines.
- **Auditability.** Every semantic token names the primitive it resolves to; every component can be traced to a semantic token; nothing floats as a raw hex.
- **Reviewability.** Changes land as diffs on a flat JSON file, not screenshots.

This solution delivers a worked `tokens.json` for a hypothetical founding-stage AI product ("Lumen"), with every token type exercised at least once: `color`, `dimension`, `fontFamily`, `fontWeight`, `number`, `duration`, `cubicBezier`, and the composite `typography` and `shadow` types.

> Version note: the DTCG spec is still a draft at the time of writing. All `$type` strings used below are those described in the DTCG format specification; where the spec is still ratifying a detail, this solution flags it inline with `<!-- needs-research: ... -->` instead of guessing.

---

## 2. Worked answer or implementation

### 2.1 File layout

A single `tokens.json` at founding-stage scale is enough. Split only when:

- Two apps consume non-overlapping subsets.
- Dark mode exceeds what a single `$extensions` block can hold cleanly.

Our file is split by *layer*, not by platform:

```
design-tokens/
  tokens.json              # primitives + semantic (single source)
  README.md                # how to edit, build pipeline reference
```

Dark mode is handled by a sibling `semantic.dark.json` that overrides only semantic token `$value`s; primitives have no mode.

### 2.2 Primitives — `tokens.json` (excerpt)

```json
{
  "color": {
    "$description": "Raw color primitives. Never consumed by components; feed only semantic tokens.",
    "gray": {
      "50":  { "$value": "#F8FAFC", "$type": "color" },
      "100": { "$value": "#F1F5F9", "$type": "color" },
      "200": { "$value": "#E2E8F0", "$type": "color" },
      "300": { "$value": "#CBD5E1", "$type": "color" },
      "400": { "$value": "#94A3B8", "$type": "color" },
      "500": { "$value": "#64748B", "$type": "color" },
      "600": { "$value": "#475569", "$type": "color" },
      "700": { "$value": "#334155", "$type": "color" },
      "800": { "$value": "#1E293B", "$type": "color" },
      "900": { "$value": "#0F172A", "$type": "color" },
      "950": { "$value": "#020617", "$type": "color" }
    },
    "blue": {
      "50":  { "$value": "#EFF6FF", "$type": "color" },
      "500": { "$value": "#3B82F6", "$type": "color" },
      "600": { "$value": "#2563EB", "$type": "color" },
      "700": { "$value": "#1D4ED8", "$type": "color" },
      "900": { "$value": "#1E3A8A", "$type": "color" }
    },
    "red": {
      "500": { "$value": "#EF4444", "$type": "color" },
      "600": { "$value": "#DC2626", "$type": "color" },
      "700": { "$value": "#B91C1C", "$type": "color" }
    },
    "green": {
      "500": { "$value": "#22C55E", "$type": "color" },
      "600": { "$value": "#16A34A", "$type": "color" }
    },
    "amber": {
      "500": { "$value": "#F59E0B", "$type": "color" },
      "600": { "$value": "#D97706", "$type": "color" }
    },
    "white":       { "$value": "#FFFFFF", "$type": "color" },
    "black":       { "$value": "#000000", "$type": "color" },
    "transparent": { "$value": "#00000000", "$type": "color" }
  },

  "space": {
    "$description": "Raw spacing scale (4px base, ratio 1.5 beyond 24).",
    "0":  { "$value": "0px",   "$type": "dimension" },
    "1":  { "$value": "4px",   "$type": "dimension" },
    "2":  { "$value": "8px",   "$type": "dimension" },
    "3":  { "$value": "12px",  "$type": "dimension" },
    "4":  { "$value": "16px",  "$type": "dimension" },
    "5":  { "$value": "20px",  "$type": "dimension" },
    "6":  { "$value": "24px",  "$type": "dimension" },
    "8":  { "$value": "32px",  "$type": "dimension" },
    "10": { "$value": "40px",  "$type": "dimension" },
    "12": { "$value": "48px",  "$type": "dimension" },
    "16": { "$value": "64px",  "$type": "dimension" },
    "24": { "$value": "96px",  "$type": "dimension" }
  },

  "radius": {
    "none": { "$value": "0px",    "$type": "dimension" },
    "sm":   { "$value": "4px",    "$type": "dimension" },
    "md":   { "$value": "8px",    "$type": "dimension" },
    "lg":   { "$value": "12px",   "$type": "dimension" },
    "xl":   { "$value": "16px",   "$type": "dimension" },
    "full": { "$value": "9999px", "$type": "dimension" }
  },

  "font": {
    "family": {
      "sans": {
        "$value": ["Inter", "ui-sans-serif", "system-ui", "sans-serif"],
        "$type":  "fontFamily"
      },
      "mono": {
        "$value": ["JetBrains Mono", "ui-monospace", "SFMono-Regular", "monospace"],
        "$type":  "fontFamily"
      }
    },
    "weight": {
      "regular":  { "$value": 400, "$type": "fontWeight" },
      "medium":   { "$value": 500, "$type": "fontWeight" },
      "semibold": { "$value": 600, "$type": "fontWeight" },
      "bold":     { "$value": 700, "$type": "fontWeight" }
    },
    "size": {
      "xs":   { "$value": "12px", "$type": "dimension" },
      "sm":   { "$value": "14px", "$type": "dimension" },
      "md":   { "$value": "16px", "$type": "dimension" },
      "lg":   { "$value": "18px", "$type": "dimension" },
      "xl":   { "$value": "20px", "$type": "dimension" },
      "2xl":  { "$value": "24px", "$type": "dimension" },
      "3xl":  { "$value": "30px", "$type": "dimension" },
      "4xl":  { "$value": "36px", "$type": "dimension" }
    },
    "lineHeight": {
      "tight":   { "$value": 1.2, "$type": "number" },
      "default": { "$value": 1.5, "$type": "number" },
      "relaxed": { "$value": 1.7, "$type": "number" }
    }
  },

  "duration": {
    "fast":     { "$value": "100ms", "$type": "duration" },
    "default":  { "$value": "200ms", "$type": "duration" },
    "slow":     { "$value": "400ms", "$type": "duration" }
  },

  "easing": {
    "standard":   { "$value": [0.2, 0.0, 0.0, 1.0],  "$type": "cubicBezier" },
    "emphasized": { "$value": [0.2, 0.0, 0.0, 0.95], "$type": "cubicBezier" },
    "linear":     { "$value": [0, 0, 1, 1],          "$type": "cubicBezier" }
  }
}
```

### 2.3 Semantic tokens — aliases to primitives

Semantic tokens live in the same file under a top-level `semantic` group. Values use the DTCG alias syntax: `"{dot.path.to.token}"`.

```json
{
  "semantic": {
    "$description": "Role-based tokens consumed by components. Never bind primitives directly inside a component.",

    "color": {
      "bg": {
        "canvas":        { "$value": "{color.white}",       "$type": "color" },
        "surface":       { "$value": "{color.gray.50}",     "$type": "color" },
        "surface-hover": { "$value": "{color.gray.100}",    "$type": "color" },
        "surface-raised":{ "$value": "{color.white}",       "$type": "color" },
        "muted":         { "$value": "{color.gray.100}",    "$type": "color" },

        "action-primary":        { "$value": "{color.blue.600}", "$type": "color" },
        "action-primary-hover":  { "$value": "{color.blue.700}", "$type": "color" },
        "action-primary-active": { "$value": "{color.blue.900}", "$type": "color" },

        "action-destructive":        { "$value": "{color.red.600}", "$type": "color" },
        "action-destructive-hover":  { "$value": "{color.red.700}", "$type": "color" },

        "action-disabled": { "$value": "{color.gray.200}", "$type": "color" }
      },

      "text": {
        "primary":              { "$value": "{color.gray.900}", "$type": "color" },
        "secondary":            { "$value": "{color.gray.700}", "$type": "color" },
        "muted":                { "$value": "{color.gray.500}", "$type": "color" },
        "on-action-primary":    { "$value": "{color.white}",    "$type": "color" },
        "on-action-destructive":{ "$value": "{color.white}",    "$type": "color" },
        "on-action-disabled":   { "$value": "{color.gray.400}", "$type": "color" },
        "link":                 { "$value": "{color.blue.700}", "$type": "color" },
        "danger":               { "$value": "{color.red.700}",  "$type": "color" },
        "success":              { "$value": "{color.green.600}","$type": "color" },
        "warning":              { "$value": "{color.amber.600}","$type": "color" }
      },

      "border": {
        "default":    { "$value": "{color.gray.200}", "$type": "color" },
        "strong":     { "$value": "{color.gray.300}", "$type": "color" },
        "input":      { "$value": "{color.gray.300}", "$type": "color" },
        "input-focus":{ "$value": "{color.blue.600}", "$type": "color" },
        "focus-ring": { "$value": "{color.blue.600}", "$type": "color" },
        "danger":     { "$value": "{color.red.600}",  "$type": "color" }
      }
    },

    "space": {
      "inset": {
        "xs": { "$value": "{space.1}", "$type": "dimension" },
        "sm": { "$value": "{space.2}", "$type": "dimension" },
        "md": { "$value": "{space.3}", "$type": "dimension" },
        "lg": { "$value": "{space.4}", "$type": "dimension" },
        "xl": { "$value": "{space.6}", "$type": "dimension" }
      },
      "stack": {
        "xs": { "$value": "{space.1}", "$type": "dimension" },
        "sm": { "$value": "{space.2}", "$type": "dimension" },
        "md": { "$value": "{space.4}", "$type": "dimension" },
        "lg": { "$value": "{space.6}", "$type": "dimension" },
        "xl": { "$value": "{space.10}","$type": "dimension" }
      }
    },

    "radius": {
      "control":  { "$value": "{radius.md}",  "$type": "dimension" },
      "surface":  { "$value": "{radius.lg}",  "$type": "dimension" },
      "pill":     { "$value": "{radius.full}","$type": "dimension" }
    }
  }
}
```

### 2.4 Composite tokens — typography and shadow

The DTCG format defines composite types whose `$value` is an object of sub-values that may themselves alias. Two composite types are shown here.

```json
{
  "semantic": {
    "typography": {
      "body": {
        "sm": {
          "$type": "typography",
          "$value": {
            "fontFamily": "{font.family.sans}",
            "fontSize":   "{font.size.sm}",
            "fontWeight": "{font.weight.regular}",
            "lineHeight": "{font.lineHeight.default}"
          }
        },
        "md": {
          "$type": "typography",
          "$value": {
            "fontFamily": "{font.family.sans}",
            "fontSize":   "{font.size.md}",
            "fontWeight": "{font.weight.regular}",
            "lineHeight": "{font.lineHeight.default}"
          }
        },
        "lg": {
          "$type": "typography",
          "$value": {
            "fontFamily": "{font.family.sans}",
            "fontSize":   "{font.size.lg}",
            "fontWeight": "{font.weight.regular}",
            "lineHeight": "{font.lineHeight.default}"
          }
        }
      },
      "heading": {
        "md": {
          "$type": "typography",
          "$value": {
            "fontFamily": "{font.family.sans}",
            "fontSize":   "{font.size.2xl}",
            "fontWeight": "{font.weight.semibold}",
            "lineHeight": "{font.lineHeight.tight}"
          }
        },
        "lg": {
          "$type": "typography",
          "$value": {
            "fontFamily": "{font.family.sans}",
            "fontSize":   "{font.size.3xl}",
            "fontWeight": "{font.weight.semibold}",
            "lineHeight": "{font.lineHeight.tight}"
          }
        }
      },
      "code": {
        "md": {
          "$type": "typography",
          "$value": {
            "fontFamily": "{font.family.mono}",
            "fontSize":   "{font.size.sm}",
            "fontWeight": "{font.weight.regular}",
            "lineHeight": "{font.lineHeight.default}"
          }
        }
      }
    },

    "shadow": {
      "sm": {
        "$type": "shadow",
        "$value": {
          "color":   "#0F172A1A",
          "offsetX": "0px",
          "offsetY": "1px",
          "blur":    "2px",
          "spread":  "0px"
        }
      },
      "md": {
        "$type": "shadow",
        "$value": [
          { "color": "#0F172A1A", "offsetX": "0px", "offsetY": "2px", "blur": "4px",  "spread": "0px" },
          { "color": "#0F172A0D", "offsetX": "0px", "offsetY": "4px", "blur": "8px",  "spread": "0px" }
        ]
      },
      "lg": {
        "$type": "shadow",
        "$value": [
          { "color": "#0F172A1A", "offsetX": "0px", "offsetY": "4px",  "blur": "8px",  "spread": "0px" },
          { "color": "#0F172A0D", "offsetX": "0px", "offsetY": "12px", "blur": "24px", "spread": "0px" }
        ]
      }
    }
  }
}
```

Notes on composites:

- `typography` sub-values may alias primitives. This is what makes "change the body size by 1px" a one-line diff.
- `shadow` `$value` may be a single shadow object or an array of them (layered shadows). Both are specified by the DTCG format.

### 2.5 Dark-mode overrides — `semantic.dark.json`

Dark mode overrides semantic values; primitives are unchanged.

```json
{
  "semantic": {
    "color": {
      "bg": {
        "canvas":         { "$value": "{color.gray.950}" },
        "surface":        { "$value": "{color.gray.900}" },
        "surface-hover":  { "$value": "{color.gray.800}" },
        "surface-raised": { "$value": "{color.gray.900}" },
        "muted":          { "$value": "{color.gray.800}" }
      },
      "text": {
        "primary":   { "$value": "{color.gray.50}" },
        "secondary": { "$value": "{color.gray.200}" },
        "muted":     { "$value": "{color.gray.400}" }
      },
      "border": {
        "default": { "$value": "{color.gray.700}" },
        "strong":  { "$value": "{color.gray.600}" },
        "input":   { "$value": "{color.gray.600}" }
      }
    }
  }
}
```

Only the overridden paths need to appear; non-overridden semantic tokens keep their default resolution. (How the pipeline merges overrides is a Style Dictionary configuration detail; see exercise-04.)

### 2.6 Annotating AI-specific tokens

Tokens that back AI-specific UI (streaming cursors, citation chips, "stop" buttons) should be semantically named and annotated. Example:

```json
{
  "semantic": {
    "color": {
      "ai": {
        "streaming-cursor": {
          "$value": "{color.blue.600}",
          "$type": "color",
          "$description": "Caret color while AI output is streaming. Should remain visible against bg/surface with ≥3:1 contrast (WCAG 2.2 SC 1.4.11 Non-text Contrast)."
        },
        "citation-chip-bg": {
          "$value": "{color.blue.50}",
          "$type": "color",
          "$description": "Background of inline citation chips. Pair with text/link for ≥4.5:1 contrast on body copy."
        }
      }
    }
  }
}
```

A WCAG-contrast comment in `$description` is not enforced by the spec, but it is read by reviewers and makes contrast failures visible at token-authoring time — before a component ships.

---

## 3. Validation steps

A reviewer can validate a submitted `tokens.json` in ~20 minutes:

1. **JSON validity.** `jq empty tokens.json` returns 0. (Or `python -m json.tool tokens.json > /dev/null`.)
2. **Type presence.** Every leaf has `$type`. Every non-composite leaf has `$value`. Grep for a leaf with `$value` but no `$type` — the Style Dictionary pipeline will infer wrongly, and Figma-import plugins will reject.
3. **Alias legality.** Every `"{...}"` in a `$value` points at an existing token. Dead aliases are the single most common bug. A simple reference-check script is a 15-line recursive walk.
4. **Primitive isolation.** No alias from `semantic.*` points to another `semantic.*` token. Semantics alias primitives only (or, in composite sub-values, alias primitives). Chains of aliases make resolution order brittle.
5. **Component purity.** No component-level consumer binds a primitive. (Verified later, in exercise-04 / exercise-05, by auditing component source for raw palette names.)
6. **Mode completeness.** For every semantic token present in light, dark either overrides it or intentionally inherits. Decide a "fully overriding" vs "patch" convention; apply it.
7. **Composite correctness.** Every `typography` has `fontFamily`, `fontSize`, `fontWeight`, `lineHeight`. Every `shadow` has `color`, `offsetX`, `offsetY`, `blur`, `spread`. Layered shadows are arrays.
8. **Naming hygiene.** Semantic token names describe *role*, not *value*. No `blue-primary`; use `action-primary` whose current value happens to be blue.
9. **Scale integrity.** Numeric scales (space, radius, font-size) are monotonic and have a stated base + ratio in the group `$description`. Random values break pipeline output and designer intuition.
10. **Description discipline.** Semantic tokens with contrast / accessibility constraints have those constraints in `$description`. AI-specific tokens cite the WCAG SC they must meet.

Automated validation at pipeline level is covered in exercise-04.

---

## 4. Rubric or review checklist

Scored 0 / 1 / 2. Starred (★) criteria are must-pass.

| # | Criterion | Score (0/1/2) |
|---|---|---|
| ★1 | **Valid JSON**; every leaf has `$type` and `$value` | |
| ★2 | **DTCG alias syntax** used correctly (`{dot.path}`), no dead references | |
| ★3 | **Primitives separated** from semantics; semantic tokens alias primitives | |
| 4 | **Composite tokens** (typography, shadow) authored, not expanded into leaves | |
| ★5 | **Role-based semantic names** — no color/value baked into the name | |
| 6 | **Numeric scale** has a stated base + ratio; monotonic | |
| ★7 | **Mode overrides** (dark) are a sibling file or an `$extensions` block, not duplicated primitives | |
| 8 | **Descriptions** on semantic tokens where constraints apply (contrast, a11y) | |
| 9 | **AI-specific tokens** named and annotated, not scattered into generic `color.blue.*` | |
| 10 | **File layout** — the tokens file is in a repo, versioned, with a README explaining edit flow | |

Scoring: 0 on any ★ → fail. Otherwise 16–20 pass, 12–15 revise, ≤ 11 rework.

---

## 5. Common mistakes

1. **Missing `$type`.** JSON parses; pipeline silently infers. Fix: always set `$type` at the leaf or at the enclosing group (DTCG allows a group-level `$type` that children inherit).
2. **Nested aliases.** `semantic.color.bg.surface` aliases `semantic.color.bg.canvas` aliases a primitive. The second hop is unnecessary — the first direct alias to a primitive is clearer and resolves faster in pipelines.
3. **Value-in-name.** `color.blue.action-primary` ties the name to the value. Fix: `color.action-primary` (role), value aliases a primitive.
4. **Duplicated primitives under dark mode.** Dark should override semantics only. Primitives are universal — if your palette changes in dark mode, you have a two-brand situation, not a two-mode situation.
5. **Composites expanded into leaves.** Authoring `button.font-size`, `button.font-family`, `button.line-height` as separate leaves defeats the `typography` composite. Fix: use composites.
6. **Dead aliases.** Rename a token; forget a reference. Pipeline either warns or silently emits the literal string `{color.blue.600}`. Fix: run an alias-check as a repo-level pre-commit.
7. **Unnamed scale.** `space-1 = 4px`, `space-2 = 8px`, `space-3 = 13px`. The reader cannot derive what comes next. Fix: state the scale (base, ratio) in the group `$description`.
8. **Encoding alpha in hex.** `#0F172A1A` is 10% opacity on `#0F172A`. This works as a value but hides the fact — a reader sees "hex plus two unexplained chars." Fix: either use `rgba()` where supported by the pipeline, or document the alpha in the token's `$description`.
9. **One file per platform.** `tokens.web.json`, `tokens.ios.json`, `tokens.android.json` *that drift*. Fix: one source; platform outputs are build artifacts from Style Dictionary (exercise-04), not hand-edited inputs.
10. **Skipping descriptions on semantic tokens.** A future maintainer reads `color.bg.action-primary: {color.blue.600}` with no context on *why*. Fix: leave the one-line "why this role exists" so the intent survives.
11. **Confusing DTCG spec status.** The DTCG format is a community-group draft; details continue to evolve. Pin the spec commit your pipeline supports; flag any speculative construct with `<!-- needs-research: ... -->` and revisit when the spec ratifies it.

---

## 6. References

### Official specifications

- **W3C Design Tokens Community Group — format specification.** Primary source for `$value` / `$type` / `$description` / `$extensions` semantics, alias syntax, composite types (`typography`, `shadow`, `border`, `transition`, `gradient`), and all type names used above. <https://tr.designtokens.org/format/> and <https://www.w3.org/community/design-tokens/>
- **WCAG 2.2** — W3C Recommendation, October 2023. SC 1.4.3 Contrast (Minimum) and SC 1.4.11 Non-text Contrast are the constraints that drive the `$description` annotations on color tokens and AI-specific tokens. <https://www.w3.org/TR/WCAG22/>

### Project documentation

- **Style Dictionary** — consumer of this DTCG file in exercise-04; its documentation describes supported `$type` names and parser behavior. <https://styledictionary.com/>
- **Figma Variables import plugins (community)** — several community plugins import DTCG-format tokens into Figma Variables; behavior varies and is outside W3C-spec scope.

### Relationship to AI-RMF / OWASP / ATLAS

- **NIST AI Risk Management Framework (AI RMF 1.0)** — MAP 3.4 (traceability) is why semantic tokens carry descriptions; GOVERN 4 (accountability) is why the tokens file is versioned, reviewed via diffs, and lives in the same repo as the product. <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** — not directly load-bearing for token authoring, but the AI-specific tokens (`ai.streaming-cursor`, `ai.citation-chip-bg`) are the design-system plumbing for surfacing the provenance / output-handling patterns the OWASP project recommends. <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS** — threat landscape catalog; cited here because any AI-system security review eventually reaches "how is model output visually distinguished from product chrome?" — a question that is answered by naming, annotating, and separating AI-specific tokens. <https://atlas.mitre.org/>

### Local exercise context

- "Lumen" is a hypothetical founding-stage AI product used only to make the file concrete. Palette values (Inter, Tailwind-style gray/blue/red ramps, 4px space base) are common practitioner defaults, not product-specific recommendations.
- JSON samples are hand-authored, not auto-generated, to make them inspectable. A real repo should emit all CSS / platform artifacts via Style Dictionary (exercise-04), not hand-edited duplicates.
