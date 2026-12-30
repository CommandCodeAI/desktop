# Brazilian Portuguese (pt-BR) localization

Translation dataset for Command Code Desktop **0.2.8**:

- `renderer.json` — 4637 desktop renderer strings: flat map of English source string → pt-BR string, `{placeholder}` tokens preserved.
- `harness.json` — 519 bundled harness / CLI strings (i18next keys), `{{placeholder}}` tokens preserved.

## Source of the strings

Extracted from the shipped 0.2.8 bundles (no public UI source is available in this repository):

- `resources/app/out/renderer/assets/index-9bfI5V6Q.js`
- `resources/app/node_modules/@commandcode/harness/dist/index.js`

The renderer locale registry currently has `["en","zh","tr","ru"]`, system resolution for BCP47 tags, and `appearance.language`. The harness has `CLI_LANGUAGES = ["en","zh"]`, `CLI_LANGUAGE_LABELS` and i18next resources. Wiring `pt` into those lists plus these dictionaries is enough for the UI and CLI to follow `pt-BR` automatically, and to expose **Português (Brasil)** as an explicit language.

## Terminology

Chosen to match common pt-BR developer-app conventions:

- `Full access` → `Acesso irrestrito`
- Effort labels `Low`, `Medium`, `High`, `Max`, `Extra high` kept in English (effort descriptions translated)
- `Search` → `Busca` / `Buscar`
- `Context` → `Contexto`
- Developer terms kept: `chat`, `branch`, `commit`, `diff`, `worktree`, `pull request`, `skill`, `prompt`, `token`, `mod`
- `worktree`, `skill`, `commit` agreement/plural fixed in post-review

## Validation

- Placeholder parity against source keys: 0 mismatches (renderer `{...}` and harness `{{...}}`).
- Applied to a local copy of the 0.2.8 desktop bundle and verified rendered UI: `document.documentElement.lang = "pt-BR"` and Portuguese welcome/settings strings.
- Patched 0.2.8 Windows bundle files pass `node --check`; script idempotency and restore verified.
- Base text machine-translated with a protected glossary, then post-processed and reviewed for UI terminology; native-speaker review welcome.

Related localization issues: `#1204`, `#781` (command-code), `#43`, `#74`, `#212` (desktop).
