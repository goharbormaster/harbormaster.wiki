# Translations

The UI is English-only out of the box, but every string goes through a key-based lookup, so language packs can be added without rebuilding.

## How it works

- All UI text is `t("dotted.key")`; the English pack
  (`frontend-react/packs/en/index.js` + the bundled
  `src/i18n/en.ts`) is the source and the fallback.
- A language pack is a folder `frontend-react/packs/<lang>/` with
  `lang.json` (metadata) and `index.js` (the same `STRINGS` export).
- The server serves packs at `/js/i18n/` and lists languages at
  `GET /api/i18n/languages`; the header language switcher appears when more
  than one pack is installed.
- Plugin field labels/hints can carry localized maps (`labels`, `hints`,
  `descriptions`) - the host picks the UI language and falls back to English.

## Adding a language

1. Copy `packs/en/` to `packs/<lang>/`.
2. Fill `lang.json` (code, name, native name) and translate the values in
   `index.js` (keep the keys).
3. Restart the server (or rebuild the image) - the pack is served
   automatically.

## What stays English

- Kubernetes API status strings (Ready, NotReady, ...) by design.
- Code, commands, paths and YAML.
- The documentation (`docs/` markdown) is English; translations of it are a
  separate convention (see `docs/translations.md`).

## Tips

- Missing keys fall back to English, so a partial pack is safe.
- Keep the pack key order sorted and identical to English (the two English
  files are kept byte-identical).
- Never put emoji prefixes in values - the React `t()` strips leading
  emoji pictographs; use Lucide icons in components instead.
