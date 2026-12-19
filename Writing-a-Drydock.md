# Writing a Drydock

A drydock implements the `plugins.PluginProvider` contract from the public SDK (`pkg/plugins` in the HarborMaster repo) and serves it over go-plugin RPC.

## 1. Start from the template

Clone [`drydock-template`](https://github.com/goharbormaster/drydock-template)
(or copy a reference drydock like `drydock-ec2` for the stdlib REST pattern).

## 2. Implement the contract

```go
type PluginProvider interface {
    GetConnectionSchema() ([]ConnFieldSchema, error)
    GetAdditionalSchema() ([]AdditionalFieldSchema, error)
    GetSettingsSchema() ([]SettingsFieldSchema, error)
    GetPerNodeSchema() ([]PerNodeFieldSchema, error)
    Init(config PluginConfig) error
    CreateVM(args CreateVMArgs) error
    DeleteVM(args DeleteVMArgs) error
    GetVMIP(args VMArgs) (string, error)
    StartVM(args VMArgs) error
    StopVM(args VMArgs) error
    GetVMPowerState(args VMArgs) (PowerState, error)
}
```

Key contracts:

- `Init` gets three namespaces: `Conn` (credentials), `Additional`
  (per-deployment) and `Settings` (operator settings). Fall back to schema
  defaults yourself - the host does not fill them.
- `CreateVM` must be **idempotent**: an existing VM resumes (powered on)
  unless `Force` recreates it.
- `DeleteVM` of an absent VM succeeds.
- `GetVMIP` may be called right after create - poll until the guest has an
  address.
- Every method is bounded by a context timeout: use `context.WithTimeout`
  on outbound calls (no context arrives over RPC).

## 3. Declare schemas

Give every field a `Hint`. Use `Target: "disk"`/`"network"` for per-node
fields - values arrive in `Disk.DiskConfig` / `Network.NetworkConfig`.

## 4. Test and build

```bash
go vet ./...
go test ./...              # fake-server tests against the provider API
gofmt -l .                 # must print nothing
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -trimpath -o mydrydock.hdp .
```

The file stem is the plugin name in HarborMaster (`mydrydock.hdp`).

## 5. Install and use

Upload in Drydocks → Install, or:

```bash
harbormaster drydock install ./mydrydock.hdp --name mydrydock
```

Then pick it as a platform in the create-cluster form.

## Rules of thumb

- Keep `go.mod` on a released SDK version - no committed local `replace`
  (CI rewrites it against a side checkout).
- Never log credentials or connection strings.
- One repo per drydock; releases are tagged `vX.Y.Z` from the plugin's own
  `release/<version>` branch.
