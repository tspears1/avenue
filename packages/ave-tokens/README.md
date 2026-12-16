# ave-tokens

Avenue's designer-owned token source and platform build pipeline.

## Source of truth

Designers edit the YAML files in `tokens/`:

- `color.yaml` — color palettes
- `dimensions.yaml` — borders, radii, sizes, icons, controls, and spacing
- `effects.yaml` — elevation and shadows
- `layout.yaml` — breakpoints, containers, z-index, and layout spacing
- `motion.yaml` — durations
- `opacity.yaml` — opacity ramp
- `ratio.yaml` — aspect ratios
- `settings.yaml` — root sizing and fluid breakpoint defaults
- `typography.yaml` — font sizes, weights, families, line heights, and tracking

Do not edit `tokens.json` directly. It is the generated canonical token document consumed by platform transformers and records its build time as an ISO-8601 UTC `generatedAt` extension.

## Authoring values

Use CSS-like scalar values:

```yaml
size:
  "1": 1rem

border:
  width:
    thin: 1px

color:
  neutral:
    "500": oklch(58% 0.007 270)
```

Use a scalar dimension for a static value:

```yaml
fontSize:
  heading:
    "6": 1.25rem
```

Use `min` and `max` for a fluid value:

```yaml
fontSize:
  heading:
    "6": { min: 1.25rem, max: 1.75rem }
```

Static values in responsive Figma collections are duplicated across all breakpoint modes. Fluid values are interpolated at each breakpoint.

Use a quoted token path for an alias:

```yaml
space:
  md: "{size.3}"
```

A shadow token may contain one layer as an object or multiple layers as an array:

```yaml
elevation:
  medium:
    - color: oklch(0% 0 0 / 8%)
      offsetX: 0px
      offsetY: 1px
      blur: 2px
      spread: 0px
    - color: oklch(0% 0 0 / 12%)
      offsetX: 0px
      offsetY: 4px
      blur: 12px
      spread: 0px
```

Every layer must define exactly `color`, `offsetX`, `offsetY`, `blur`, and `spread`. Multi-layer shadows remain arrays in canonical tokens, serialize naturally as comma-separated CSS shadows, and become multi-effect Figma Effect Styles.

## Unit rules

Authoring units are defined by the shared registry exported from `ave-tokens/rules`. The current vocabulary is:

| Quantity | Units | Figma conversion |
|---|---|---|
| Length | `px`, `rem`, `em`, `ch` | `px` passes through, `rem` uses `rootFontSize`, and contextual `em`/`ch` values are explicitly unsupported when pixels are required |
| Time | `ms`, `s` | Both convert to milliseconds when requested |

Each rule declares its canonical symbol, true lexical aliases, quantity, family, CSS serialization capability, conversions, and required context. Adding a unit requires defining and registering a rule plus contract tests; parser and platform switches should not be edited independently.

Aliases are only for symbols with identical semantics in every context. For example, `vw` and `vi` must be separate future rules because physical viewport width and logical viewport inline size differ in vertical writing modes.

## Expressions

The compiler recognizes a reserved expression shape for future `min`, `max`, `calc`, `round`, and `mod` operators. Expressions are intentionally rejected until their unit validation and platform behavior are implemented.

## Transformation configuration

The JSON files in `schemas/` are executable routing configuration, not authoring documentation or full JSON Schemas. They deliberately contain only decisions that can change how values are routed:

- `source-transform.json` maps each YAML group to a canonical `namespace`, token `type`, optional `behavior`, and path-specific `overrides`.
- `figma-transform.json` maps canonical paths and types to variable collections, local Figma styles, or an explicit exclusion.

Transformation behavior that is invariant for Avenue—such as canonical extension locations, OKLCH conversion, rem conversion, alias preservation, and artifact identity—is implemented and tested in code rather than repeated as descriptive config.

Both configs use a required `$schemaVersion` and reject unknown fields at every supported level. A stale version or obsolete field fails early instead of being silently ignored. When changing a config contract, update its supported version and add a migration/parity test proving generated output either remains identical or changes intentionally.

The current designer authoring contract is documented in this README and enforced by the compiler. A machine-readable `authoring.schema.json` can be added when the planned token editor needs one; until then, the routing configs should not duplicate authoring-value contracts.

## Commands

Compile YAML into canonical tokens:

```bash
pnpm --filter ave-tokens build:source
```

Build all token outputs:

```bash
pnpm build:tokens
```

Check that generated files are current without writing:

```bash
pnpm --filter ave-tokens check
```

Run tests:

```bash
pnpm --filter ave-tokens test
```

## Published Figma artifact

GitHub Actions validates token changes on relevant pull requests and branch pushes. The CI flow installs only the `ave-tokens` dependency closure, builds `ave-cli`, runs the token tests, checks that the committed `tokens.json` matches the YAML source, and then validates and builds the Figma artifact. Successful runs on `main` publish only `figma-tokens.json` and `manifest.json` to GitHub Pages; pull requests and other branches validate without deploying. A manually dispatched workflow can build any selected ref, but deploys only when run for `main`.

The Pages feed is a public URL. It does not provide authenticated access to private repository contents, and the Figma importer does not support private raw GitHub URLs. Repositories that must keep token artifacts private need a separately authenticated hosting mechanism rather than GitHub Pages or a private `raw.githubusercontent.com` URL.

## REST sync: sandbox

The manual **Sync Figma sandbox** workflow (`.github/workflows/sync-figma-sandbox.yml`) updates variables directly through the Enterprise Variables REST API. It does not use GitHub Pages. Node.js 24+ is required for the shared TypeScript reconciliation core.

### GitHub setup and first run

Configure the repository environment **`figma-sandbox`**:

- Secret `FIGMA_ACCESS_TOKEN`: a personal access token with `file_variables:read` and `file_variables:write`. Its owner must have the required Enterprise membership, Full seat, and edit access. Never commit the token. Assign an owner for expiration/rotation.
- Variable `FIGMA_FILE_KEY`: `gJwI7pwpT3hMfZAKk0X48h` (the Avenue sandbox). Use the key, not the full URL. The workflow validates this destination before making API calls.

After the workflow is merged to `main`:

1. Open **Actions → Sync Figma sandbox → Run workflow** on `main`.
2. Leave **Write changes to the sandbox** unchecked for the first run. This performs authenticated reads and shows the planned creates/updates without writing.
3. Review the job summary and `figma-sandbox-sync-reports` artifact, including `plan.json` and `payload.json`.
4. Run again with the checkbox enabled to create/update variables. Apply mode rechecks the snapshot before writing and verifies the result with another read.
5. Run another dry run: it should report no changes.

The workflow has no push/PR triggers, only runs on `main`, and serializes runs without canceling in-flight writes. Automatic sync and a production destination are intentionally not enabled. Changing the sandbox destination requires updating its guard; a future production workflow should use a separate GitHub environment and approval policy.

### Behavior and boundaries

- YAML remains the source of truth. Managed Figma edits are overwritten by an applicable sync; edits made only in Figma are not exported to YAML.
- Missing collections, modes, and variables are created. Existing IDs are preserved. Removed tokens and unrelated content are not deleted.
- Source identity is stored in each variable description as `[avenue:sourcePath=<URI-encoded-path>]`. Do not edit/remove these markers. Variable display-name changes can preserve IDs; source-path changes require an explicit migration. A changed path with a different name creates a new variable and preserves the old one; a conflicting name blocks the sync. Collection moves and type changes are blocked rather than silently recreating bindings.
- Ambiguous names/identities, unsupported snapshots (including extended collections, deleted-but-referenced entities, or composed colors), and oversized payloads fail closed. The adapter does not silently skip unsupported state.
- Verification accepts exact float32 representations of numeric/color values. For FLOAT variables requesting `FONT_WEIGHT`, it also recognizes the observed REST read-back spelling `FONT_STYLE`; writes still use `FONT_WEIGHT`. Other scope, type, identity, metadata, and alias differences remain enforced.
- Effect Styles, including shadows, are **not** written by the Variables REST API. The report states how many were omitted; use the plugin for them.
- Library publishing and updates to consuming files remain separate Figma steps. Updating the library's local variables does not publish them.
- The pre-write state check is best-effort, not a lock. Avoid simultaneous manual/plugin edits to the destination while syncing.
- POST requests are not automatically retried: if the response is lost, the write might have succeeded. Rerun a dry run before retrying.

Reports include the pre-write GET snapshot (`before.json`), requested payload, plan, and successful result. They contain design/file data, never the credential; GitHub retains them for seven days. Local `.figma-sync/` reports are gitignored. The snapshot is an audit/recovery aid, not an automatic rollback tool. Reapplying a previous token revision can restore managed values, but no destructive rollback or ID recreation is performed.

For local use, build the artifact first and supply `FIGMA_FILE_KEY` and `FIGMA_ACCESS_TOKEN` through your shell/secret manager (there is no automatic `.env` loading):

```bash
pnpm --filter ave-cli build
pnpm --filter ave-tokens check:source
pnpm --filter ave-tokens build:figma
pnpm --filter ave-tokens sync:figma          # dry run
pnpm --filter ave-tokens sync:figma --apply  # explicit write
```

## Figma importer

The non-destructive Variables and local Styles importer lives in `figma-plugin/`. It creates or updates routed variables and Effect Styles while preserving unmentioned Figma content. Build it with:

```bash
pnpm build:tokens-plugin
```

See `figma-plugin/README.md` for local installation, GitHub Pages source, and plugin ID setup.
