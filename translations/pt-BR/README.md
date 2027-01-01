# Brazilian Portuguese (pt-BR) localization

Translation dataset for Command Code Desktop **0.2.9** (updated from 0.2.8):

- `renderer.json` — 4662 desktop renderer strings: flat map of English source string → pt-BR string, `{placeholder}` tokens preserved.
- `harness.json` — 519 bundled harness / CLI strings (i18next keys), `{{placeholder}}` tokens preserved.

## Source of the strings

Extracted from the shipped 0.2.9 bundles (no public UI source is available in this repository):

- `resources/app/out/renderer/assets/use-speech-preparation-*.js` / `index-*.js`
- `resources/app/out/main/chunks/app-*.js`
- `resources/app/node_modules/@commandcode/harness/dist/index.js`

The renderer locale registry currently has `["en","zh","tr","ru"]`, system resolution for BCP47 tags, and `appearance.language`. The harness has `CLI_LANGUAGES = ["en","zh"]`, `CLI_LANGUAGE_LABELS` and i18next resources. Wiring `pt` into those lists plus these dictionaries is enough for the UI and CLI to follow `pt-BR` automatically, and to expose **Português (Brasil)** as an explicit language.

## Terminology & Contextual Review

Chosen to match common pt-BR developer-app conventions:

- `Full access` → `Acesso irrestrito`
- `Run` / `Running` / `Ran` → `Executar` / `Executando` / `Executado` (fixed literal `Corre`/`Correndo` in command/permission buttons)
- `Shell`, `Menu`, `Branch`, `Hook`, `Checkpoint`, `Worktree`, `Pull` kept / translated in proper developer context (e.g. `Key ending {last4}` → `Chave terminando em {last4}`, `OpenAI chat completions` → `OpenAI Chat Completions`)
- Effort labels `Low`, `Medium`, `High`, `Max`, `Extra high` kept in English (effort descriptions translated)
- `Search` → `Busca` / `Buscar`
- `Context` → `Contexto`
- Developer terms kept: `chat`, `branch`, `commit`, `diff`, `worktree`, `pull request`, `skill`, `prompt`, `token`, `mod`, `shell`, `hook`
- CLI slash commands and arguments (e.g. `/rc user <id>`) kept verbatim

## Validation

- Placeholder parity against source keys: 0 mismatches (renderer `{...}` and harness `{{...}}`).
- Applied to a local copy of the 0.2.9 desktop bundle and verified rendered UI: `document.documentElement.lang = "pt-BR"` and Portuguese welcome/settings/permission strings.
- All patched 0.2.9 ES module bundles pass `vm.SourceTextModule` syntax validation.
- Reviewed for UI context and permission/action terminology; native-speaker review welcome.

Related localization issues: `#1204`, `#781` (command-code), `#43`, `#74`, `#212` (desktop).
