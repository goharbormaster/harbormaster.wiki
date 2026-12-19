# Drydocks

Drydocks are the infrastructure provisioner plugins: standalone RPC
binaries (`.hdp`) that create and control the VMs behind your clusters.
HarborMaster talks to them through the go-plugin SDK in `pkg/plugins`.

## The Drydocks view

Header → **Drydocks** shows installed plugins with their platform
(`os/arch`), declared fields count, README and settings.

![Drydocks view](images/drydocks.png)

## Installing a drydock

```bash
# by repository slug (SHA-256-verified GitHub release)
harbormaster drydock install goharbormaster/drydock-vmware-workstation

# by bare name through the plugin index
harbormaster drydock install proxmox

harbormaster drydock list
harbormaster drydock info vmware-workstation
```

From the UI: **Install Drydock** uploads a binary or installs by name
(`drydocks:manage` permission - installing a plugin is code execution).
Plugins land under `<data-dir>/plugins/drydocks/<os>/<arch>/`.

## Configuring

- **Connection/additional fields** are filled per cluster in the create form
  or Cluster Settings (rendered from the plugin schema).
- **Per-disk / per-interface fields** appear in the node pool editors.
- **Plugin settings** (timeouts etc.) live in Settings → Drydocks, rendered
  from the plugin's settings schema.

## Removing

**Remove** uninstalls the plugin binary (existing cluster records keep
their stored connection values, but operations need the plugin again).

## Reference drydocks

VMware Workstation, Proxmox VE, Hetzner, vSphere, EC2, OpenStack, Incus,
libvirt, Docker and a mock plugin - each in its own repository. See
[Writing a Drydock](Writing-a-Drydock) to build your own.

## Troubleshooting

- "plugin not found": check the binary name/platform path and that the
  server's `<data-dir>/plugins` was scanned (restart after manual copies).
- Connection test failures surface in the deploy job log with the plugin's
  own error text.
- Windows: stop the server before replacing `.hdp` binaries - they are
  locked while running.
