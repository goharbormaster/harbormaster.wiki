# Themes

HarborMaster ships four built-in theme families in dark and light modes, and supports runtime themes without rebuilding.

## Using themes

- Header → the moon/sun toggle switches dark/light.
- User Settings (profile menu) → theme picker for the full list
  (Neon Grid, Neon Sunset, Phosphor, Default, ...).
- The choice is stored per user (server-side for managed users, browser
  storage otherwise).

## How theming works

- Every theme declares a palette of CSS variables per `[data-theme]` block
  in `frontend-react/src/index.css` (legacy vars like `--bg`, `--card`,
  `--success`); shadcn/Tailwind tokens derive from them.
- Built-in theme metadata lives in `frontend-react/themes/<family>/theme.json`.
- Status colors always come from tokens - never hardcoded - so every theme
  stays readable.

## Adding a runtime theme (no rebuild)

Drop a theme under `<data-dir>/themes/<name>/`:

```text
themes/
└── my-theme/
    ├── theme.json     # name, label, dark/light, color metadata
    └── theme.css      # CSS variable overrides
```

HarborMaster serves it at `/themes/my-theme/theme.css` and lists it in the
picker. See `docs/themes.md` (Documentation view) for the full variable
contract.

## Tips

- Dark/light variants are separate entries; the toggle picks the matching
  mode when available.
- A theme only needs to override the variables it changes - the rest fall
  back to the default family.
- Hover surfaces must differ from the background in every family; check
  your theme in both modes.
