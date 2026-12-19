# Writing a Barrelman

A barrelman implements the `plugins.Alerter` contract from the public SDK (`pkg/plugins`) and serves it over go-plugin RPC.

## 1. Start from the template

Clone [`barrelmen-template`](https://github.com/goharbormaster/barrelmen-template)
or copy a reference barrelman (e.g. `barrelman-webhook` for a generic
HTTP delivery).

## 2. Implement the contract

```go
type Alerter interface {
    GetSchema() ([]ConnFieldSchema, error)
    Init(config map[string]string) error
    Notify(alert Alert) error
}
```

`Alert` carries: `ID`, `Event`, `Severity` (`info|warning|critical`),
`Title`, `Body`, `ClusterID`/`ClusterName`, `Domain`, `JobID`, `Action`,
`Error`, `Timestamp`, `Labels`.

Rules:

- `Notify` is fire-and-forget from the plugin's side: retries and routing
  are the host's job. Return an error with the channel's response text so
  the operator sees it.
- Never log the connection secrets (webhook URL, tokens).
- Respect the channel's payload limits - truncate.

## 3. Declare schema and Logger

```go
var ConnectionSchema = []plugins.ConnFieldSchema{
    {Key: "webhookURL", Label: "Webhook URL", Type: "password", Required: true, Hint: "Where alerts are POSTed."},
}
```

Log JSON to stderr in the hclog shape the host expects (`@message`,
`@level`) - the template's `main.go` wires that for you.

## 4. Test and build

```bash
go vet ./...
go test ./...      # httptest fake of the channel API
gofmt -l .
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -trimpath -o slack.hbp .
```

The file stem is the barrelman name in HarborMaster (`slack.hbp`).

## 5. Install

```bash
harbormaster barrelman install ./slack.hbp --name slack
```

Then configure it in a scope editor and send a test alert - see
[Barrelmen and Alerting](Barrelmen-and-Alerting).

## Release

Each barrelman repo releases from its own `release/<version>` branch with
annotated `vX.Y.Z` tags; the release workflow cross-builds `.hbp` binaries
for 5 platforms plus `checksums.txt`.
