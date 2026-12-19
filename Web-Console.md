# Web Console

The web console is an in-browser terminal that runs `harbormaster` CLI commands **as you** - with your permissions forwarded to the API.

## Opening it

Hover the bottom edge of the UI (or press the console shortcut) to reveal the drawer. It is available when your user has the console enabled (User Settings → show console; managed users store the preference server-side, others in the browser).

## Running commands

```text
$ harbormaster cluster list
$ harbormaster status --cluster demo
$ harbormaster drydock info proxmox
$ harbormaster export -o harbor.yaml
```

- Tab completion covers commands and flags.
- Output is tail-capped while long commands run.
- Each command is RBAC pre-checked, and the API enforces the same
  permission on the forwarded identity - the console can never exceed
  your own rights.

## Safety rules

- The child process gets an allowlisted environment only: server env and
  secrets are never inherited.
- `--server`/`--token` overrides are rejected (you can't point the console
  at another server).
- Dangerous subcommands are blocked: `serve`, `credential` mutations,
  `config` file edits and as-code file operations.

## Tips

- Use it for quick checks without leaving the UI; scripts belong in a real
  terminal.
- The exec endpoint is `POST /api/console/exec` (permission-gated).
- If the drawer doesn't appear, check your console preference in User
  Settings.
