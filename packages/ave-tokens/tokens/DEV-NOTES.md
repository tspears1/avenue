# ave-tokens: compiler and routing changes needed

## 1. Shadow layers: aliased color + opacity

`effects.yaml` now writes shadow layers like this:

```yaml
- { color: "{neutral-light.950}", opacity: "{opacity.10}", offsetX: 0px, offsetY: 16px, blur: 16px, spread: -8px }
```

`compileShadowLayer` currently rejects both parts: `color` must be an `oklch()` literal, and only `color`, `offsetX`, `offsetY`, `blur` and `spread` are allowed.

Needed:

- **Source compiler:** allow `color` to be an alias to a color token, and accept an optional `opacity` field (an alias to an `opacity.*` number token, or a 0–1 number). Validate the alias types in `validateCanonical`.
- **CSS output:** keep the reference live with relative color syntax:
  `oklch(from var(--ave-neutral-light-950) l c h / var(--ave-opacity-10))`
- **Figma output:** Effect Styles can bind a color variable, but the variable's alpha wins. Resolve color + opacity to a flat RGBA for the effect, or create alpha color variables. Your call.
- **Routing:** add `opacity.yaml` as a new source with an `opacity` mapping (`type: number`).
- **Figma routing:** add an `opacity.*` rule to `figma-transform.json` (`FLOAT`, scope `OPACITY`). Figma opacity variables take 0–100, so the source's 0–1 values need converting. Without a rule or an exclusion, the Figma build has nowhere to send these tokens.
- **README:** add `opacity.yaml` to the source file list.

## 2. `source-transform.json` updated

A new `source-transform.json` maps every group in the current partials. Namespaces now match the YAML group names (kebab-case), so canonical paths, aliases and CSS names line up: `font-size.heading-1` → `--ave-font-size-heading-1`. Typography points at `typography.yaml`; the design team is picking between `typography-by-property.yaml` and `typography-by-style.yaml` and will rename the winner. The mapping follows by-property. by-style replaces the last five groups with `text-style`.

The config is right, but the build still needs these compiler changes:

- **Aliased fluid values:** `{ min: "{size.6}", max: "{size.12}" }` fails because `min` and `max` must be literals. This affects `layout.space`, semantic `font-size`, `paragraph-spacing`, `space-before` and `space-after`.
- **String type:** `text-transform` (`uppercase`) needs a `string` token type. The config already uses it, so config validation fails until it's added.
- **Shadow aliases + opacity:** see section 1.

## 3. `figma-transform.json` needs the same update

Every token must match a variable rule, a style rule, or an exclusion, or the Figma build fails.

- **Rename paths** to the new namespaces: `fontWeight.*` → `font-weight.*`, `fontFamily.*` → `font-family.*`, `fontSize.**` → `font-size.**`, `lineHeight.*` → `line-height.*`, `letterSpacing.*` → `letter-spacing.*`, `zIndex.*` → `z-index.*`.
- **Remove** rules for groups that no longer exist: `control.size.*`, `space.*`, `container.*`.
- **Route or exclude** the new groups: color ramps (`neutral-light.*` etc., replacing `color.**`), `focus.*`, `icon.stroke.*`, `grid.*`, `opacity.*`, `line-length.*`, `text-underline.*`, `text-transform.*`, `paragraph-spacing.*`, `list-spacing.*`, `space-before.*`, `space-after.*`.

## 4. Remaining camelCase

Designer-facing names are now kebab-case, except keys the compiler hard-codes:

- `settings.yaml`: `rootFontSize`, `minBreakpoint`, `maxBreakpoint`
- shadow layers: `offsetX`, `offsetY`

Renaming these needs compiler changes first. Token type names (`fontFamily`, `fontWeight`) and JSON config keys are internal and can stay.
