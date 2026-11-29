# Live response

Run investigation commands on an endpoint and collect the results. Route: `/live-response`.

> The page itself has no role check. Real permission is enforced by the server. Check the server behaviour before you grant access.

## Console

1. Pick an endpoint from the **Endpoint** drop-down. The header shows CONNECTED or OFFLINE, whether the host is isolated, and how old the last poll is.
2. Run an approved action from the left-hand list. Artifacts show their parameters. Under **Advanced**, set a timeout in seconds and a maximum row count.
3. Or type a command such as `Windows.System.Pslist key=value`, then Run.
4. Finished flows appear in **Collected results**. Each flow has tabs for results, logs and the request. You can cancel a flow, page results 500 rows at a time, and download CSV or JSON.

Flows refresh every 2 seconds while active and every 10 seconds otherwise.

## Artifacts

- List, create ("New artifact" starts from a YAML template), edit, and delete with confirmation.
- Built-in artifacts are read-only. Copy one as a custom artifact to change it.
- There are 37 built-in artifacts.

## Legacy tasks

The older engine. Run a task on all online agents or on one agent. File tasks take a path. A "fleet hunt" runs an artifact across the fleet by name.

## AI-run flows

The AI investigator can run read-only artifacts as part of a case. See [Cases](Cases#ai-investigation). It may author `AI.*` artifacts. It never isolates, kills or blocks on its own.
