# Prometheus metrics for YBA universes

YBA bundles a Prometheus instance that scrapes every node, pod, master, tserver, ybc and node-exporter in every universe it manages. There are three ways to read those metrics — pick one based on what you need.

| Surface | Endpoint | When to use |
|---|---|---|
| **Bundled Prometheus** (recommended for ad-hoc queries) | `http://<yba-host>:9090/api/v1/...` | Full PromQL, range queries, label discovery. **No auth** by default — protect at the network layer. |
| **YBA metrics proxy** | `POST /api/v1/customers/{cid}/metrics` (uses the API token) | Replicates the YBA dashboard panels by name (`metrics: ["tserver_rpcs_per_sec", ...]`). Auth-gated, returns the dashboard's own pre-cooked queries. Use for parity with the UI. |
| **YBA's own scrape endpoint** | `GET /prometheus_metrics` (no `/api/v1` prefix) | YBA process metrics only (not universe metrics). Useful for monitoring YBA itself. |

The rest of this file covers the bundled-Prometheus path, which is what the queries the user is most likely to write target.

## Connecting

Default URL: `http://<yba-host>:9090` — HTTP, no auth, **only** reachable from the YBA host's network. If YBA is on Kubernetes, port-forward the YBA platform pod's `9090` container port (Prometheus is a sidecar in the same `yugaware` pod).

```bash
# VM / installer
curl "http://yba.internal:9090/api/v1/query?query=up"

# Kubernetes (port-forward locally)
kubectl -n yb-platform port-forward svc/yba-yugaware-ui 9090:9090
curl "http://localhost:9090/api/v1/query?query=up"
```

### If you don't already know the namespace / pod / context (do this first)

Don't assume `yb-platform` / `yba-yugaware-ui` — names and namespaces vary per install, and **the YBA platform often lives in a different kube context (and even a different cluster) than the universe's nodes.** Discover them explicitly before port-forwarding:

```bash
# 1. List your contexts — the YBA platform may not be in your current one.
kubectl config get-contexts

# 2. Find the YBA platform pod (search every namespace, every context you have).
#    The pod name contains "yugaware"; Prometheus is a container inside it.
kubectl --context <ctx> get pods -A | grep -i yugaware
#   -> e.g.  yb-platform   yba-yugaware-0   4/4   Running   ...   (namespace = first column)

# 3. Port-forward 9090 from that pod (works whether or not a Service exists).
kubectl --context <ctx> -n <ns> port-forward pod/<yugaware-pod> 9090:9090 &
curl "http://localhost:9090/api/v1/query?query=up"
```

For the **universe's own pods** (tserver/master — needed for SQL access and for building `pod_name`/`namespace` selectors), discover them by name (most robust — label schemes vary by chart version):

```bash
kubectl --context <ctx> get pods -A | grep yb-tserver   # tserver pods
kubectl --context <ctx> get pods -A | grep yb-master    # master pods
# Namespace is the first column. Pods are <helm-release>-yb-tserver-N and <helm-release>-yb-master-N, or
# yb-tserver-N and yb-master-N on universes that use the old naming style.
# Label alternative: -l app.kubernetes.io/name=yb-tserver   (old naming style: -l app=yb-tserver)
```

> **Simplest path when port-forward is blocked or the platform pod is hard to find (recommended for quick triage / lower-capability models):** skip Prometheus entirely and use the **YBA metrics proxy** — `POST /api/v1/customers/{cid}/metrics` with the API token (see the table above and the "YBA proxy alternative" section below). It needs only the YBA URL + token you already have, no kubectl, no port-forward — and returns the same series the YBA UI panels render. Prefer the bundled Prometheus when you need ad-hoc PromQL; fall back to the proxy whenever reaching `:9090` is any trouble.

The two endpoints you need:

- `GET /api/v1/query?query=<promql>&time=<rfc3339>` — instant query at a single point in time.
- `GET /api/v1/query_range?query=<promql>&start=<rfc3339>&end=<rfc3339>&step=<seconds>s` — range query over a window.

Response shape (range query):

```json
{"status": "success",
 "data": {
   "resultType": "matrix",
   "result": [
     {"metric": {"service_method": "SelectStmt", ...},
      "values": [[1716998400, "12.34"], [1716998460, "13.07"], ...]}
   ]
 }}
```

Each `values[i]` is `[unix_seconds, "string_value"]`.

## Identifiers you need from the YBA API

PromQL filters reference labels that map to YBA concepts. Pull them from the YBA API and substitute them into the query.

| PromQL label | Where it comes from |
|---|---|
| `node_prefix` | `GET /api/v1/customers/{cid}/universes/{uni}` → `universeDetails.nodePrefix`. Looks like `yb-<env>-<universe-name>-<n>` (cloud) or `yb-<id>-<region>-<az>-<...>` (k8s). |
| `pod_name=~...` (k8s) | `universeDetails.nodeDetailsSet[].cloudInfo.kubernetesPodName` from the same response, joined with `\|`. Do not use `nodeName`: it is the pod name without its Helm release, and with the zone added on a multi-zone provider (`yb-tserver-0_<az>`), so it usually matches no `pod_name` (it is the same only with the old naming style on a single-zone provider). If `kubernetesPodName` is blank, use the first part of `cloudInfo.private_ip`, as YBA does. |
| `namespace=~...` (k8s) | `universeDetails.nodeDetailsSet[].cloudInfo.kubernetesNamespace` (deduplicated, joined with `\|`). |
| `service_type` | Component being scraped: `SQLProcessor` (YSQL/YCQL), `TabletServerService` (read/write paths), `ConsensusService`, `RaftServer`, etc. |
| `server_type` | `yb_cqlserver`, `yb_ysqlserver`, `yb_tserver`, `yb_master`. |
| `service_method` | RPC method name — varies per `service_type`. |

A tiny Python helper to assemble these from a universe response:

```python
def universe_promql_labels(universe: dict) -> dict:
    d = universe["universeDetails"]
    nodes = d.get("nodeDetailsSet", [])

    def pods(role: str) -> list[str]:
        infos = [n.get("cloudInfo") or {} for n in nodes if n.get(role)]
        names = [i.get("kubernetesPodName") or (i.get("private_ip") or "").split(".")[0]
                 for i in infos if i.get("kubernetesNamespace")]      # Kubernetes nodes only
        return [name for name in names if name]

    return {
        "node_prefix": d.get("nodePrefix"),
        "namespaces":  sorted({n["cloudInfo"].get("kubernetesNamespace")
                               for n in nodes if n.get("cloudInfo", {}).get("kubernetesNamespace")}),
        "tserver_pods": pods("isTserver"),
        "master_pods":  pods("isMaster"),
    }
```

## Useful queries

All queries below assume `node_prefix` is the value you fetched from the universe API response. Substitute it at the call site (use Python f-strings or `string.Template` rather than gluing strings).

### YCQL operations per second, by statement type

```promql
sum(avg_over_time(rpc_irate_rps{
    service_type="SQLProcessor",
    node_prefix="yb-dev-universe-914787231",
    server_type="yb_cqlserver",
    service_method=~"SelectStmt|InsertStmt|UpdateStmt|DeleteStmt|OtherStmts|Transaction"
}[30s])) by (service_method)
```

For YSQL, swap `server_type="yb_cqlserver"` for `server_type="yb_ysqlserver"` and the same `service_method` regex applies.

### YCQL latency (microseconds), by statement type

A canonical "average over the window" pattern: divide the rate of `_sum` (microseconds) by the rate of `_count` (operations); the result is a mean in microseconds.

```promql
(
  avg(rate(rpc_latency_sum{
    service_type="SQLProcessor",
    node_prefix="yb-dev-universe-914787231",
    server_type="yb_cqlserver",
    service_method=~"SelectStmt|InsertStmt|UpdateStmt|DeleteStmt|OtherStmts|Transaction"
  }[30s])) by (service_method)
)
/
(
  avg(rate(rpc_latency_count{
    service_type="SQLProcessor",
    node_prefix="yb-dev-universe-914787231",
    server_type="yb_cqlserver",
    service_method=~"SelectStmt|InsertStmt|UpdateStmt|DeleteStmt|OtherStmts|Transaction"
  }[30s])) by (service_method)
)
```

For p99 instead of average: YugabyteDB exports **no `_bucket` histograms**, so `histogram_quantile` returns nothing. Percentiles are a gauge series, `rpc_latency` itself (raw `handler_latency_*`), with a `quantile` label of `p50`, `p95`, `p99`, `mean`, `min` or `max`:

```promql
max(max_over_time(rpc_latency{
    service_type="SQLProcessor", node_prefix="yb-dev-universe-914787231",
    server_type="yb_cqlserver", service_method=~"Select.*|Insert.*", quantile="p99"
}[1m])) by (service_method)
```

YSQL statement series (`server_type="yb_ysqlserver"`) have no quantile series on 2025.2.1 (only `_sum` / `_count`); take YSQL percentiles from `pg_stat_statements` (`yb_get_percentile`) instead.

### Container CPU (Kubernetes universe), as a percentage of the CPU request

`container_cpu_usage` is a YBA recording rule that divides the cores used by the pod's CPU request, so 100 means the whole request, not one core and not the limit. For cores, use `rate(container_cpu_usage_seconds_total{...}[2m])`.

```promql
avg(avg_over_time(container_cpu_usage{
    container_name="yb-tserver",
    namespace=~"default|default|default",
    pod_name=~"ybuniverse-914787-urope-west2-a-uamw-yb-tserver-0|ybuniverse-914787-urope-west2-b-vamw-yb-tserver-0|ybuniverse-914787-urope-west2-c-wamw-yb-tserver-0"
}[30s])) * 100
```

Build the `pod_name=~...` regex from `universe_promql_labels()["tserver_pods"]` joined with `|`. The `namespace=~...` list is the deduped set of namespaces the universe spans. For master CPU, swap `container_name="yb-master"` and the master-pod regex.

### Container memory (Kubernetes), as bytes

```promql
sum(container_memory_working_set_bytes{
    container_name="yb-tserver",
    namespace=~"default",
    pod_name=~"<tserver-pod-regex>"
}) by (pod_name)
```

### CPU on cloud nodes (node-exporter), as a percentage

For non-Kubernetes universes the `container_*` series do not exist; use `node_cpu_seconds_total` from node-exporter:

```promql
100 - avg(rate(node_cpu_seconds_total{
    node_prefix="yb-dev-universe-914787231",
    mode="idle"
}[1m])) by (exported_instance) * 100
```

### Disk space used per node

YBA adds a `saved_name` label that holds the metric name, so subtracting one series from another needs `ignoring(saved_name)`. Without it the query returns nothing.

```promql
sum(node_filesystem_size_bytes{
    node_prefix="yb-dev-universe-914787231",
    mountpoint=~"/mnt/d.*"
}
 - ignoring(saved_name) node_filesystem_free_bytes{
    node_prefix="yb-dev-universe-914787231",
    mountpoint=~"/mnt/d.*"
}) by (exported_instance)
```

### Tablet leader count per tserver (placement balance)

```promql
sum(is_raft_leader{node_prefix="yb-dev-universe-914787231", export_type="tserver_export"}) by (exported_instance)
```

`tablet_leaders` is absent on some builds (e.g. 2025.2). In the 2025.2 default export each `is_raft_leader` series is per table (no `tablet_id` label) and its value is the number of that table's tablets this node leads, so `sum` it per node; never count series equal to 1. Scope to tservers: masters export it too.

If counts are very uneven, the universe is leader-imbalanced — relevant when you've just resized or added zones.

### WAL replication lag (xCluster / read-replica)

```promql
max(async_replication_committed_lag_micros{node_prefix="yb-dev-universe-914787231"}) by (table_id) / 1e6
```

Returns committed lag per replicated table in seconds.

## Discovering metric and label names

Two endpoints are invaluable when writing a new query:

```bash
# All metric names matching a substring
curl -sG "http://yba:9090/api/v1/label/__name__/values" --data-urlencode 'match[]={node_prefix="yb-dev-universe-914787231"}' \
  | jq '.data[]' | grep -i latency

# All values a label takes for a given metric
curl -sG "http://yba:9090/api/v1/series" --data-urlencode 'match[]=rpc_latency_count{node_prefix="yb-dev-universe-914787231"}' \
  | jq '.data[].service_method' | sort -u
```

Use these instead of guessing label names — the YugabyteDB tserver/master surface has hundreds of metrics with overlapping naming conventions.

## Python helper

Composes range queries against the bundled Prometheus and returns a flat list of `(labels, [(timestamp, value), ...])` tuples.

```python
import datetime as dt
import requests

def prom_range(prom_url: str, query: str, *, minutes: int = 60, step_s: int = 30,
               verify: bool = True) -> list[tuple[dict, list[tuple[dt.datetime, float]]]]:
    end = dt.datetime.now(dt.timezone.utc)
    start = end - dt.timedelta(minutes=minutes)
    r = requests.get(
        f"{prom_url.rstrip('/')}/api/v1/query_range",
        params={"query": query,
                "start": start.isoformat(timespec="seconds"),
                "end":   end.isoformat(timespec="seconds"),
                "step":  f"{step_s}s"},
        timeout=30, verify=verify,
    )
    r.raise_for_status()
    body = r.json()
    if body.get("status") != "success":
        raise RuntimeError(f"Prometheus error: {body}")
    return [
        (s["metric"], [(dt.datetime.fromtimestamp(t, dt.timezone.utc), float(v))
                       for t, v in s["values"]])
        for s in body["data"]["result"]
    ]
```

Composing a query for a specific universe:

```python
universe = yba_request(**yba, endpoint=f"/api/v1/customers/{cid}/universes/{uni}")
prefix   = universe["universeDetails"]["nodePrefix"]

ycql_qps = (
  f'sum(avg_over_time(rpc_irate_rps{{'
  f'service_type="SQLProcessor", node_prefix="{prefix}", '
  f'server_type="yb_cqlserver", '
  f'service_method=~"SelectStmt|InsertStmt|UpdateStmt|DeleteStmt|OtherStmts|Transaction"'
  f'}}[30s])) by (service_method)'
)

for labels, points in prom_range("http://yba.internal:9090", ycql_qps, minutes=15):
    print(labels["service_method"], points[-1])
```

## PowerShell helper

```powershell
function Invoke-YbaPromQuery
{
    [CmdletBinding()]
    param(
        [Parameter(Mandatory)] [System.Uri]$PrometheusUrl,   # e.g. http://yba.internal:9090
        [Parameter(Mandatory)] [String]$Query,
        [Int]$Minutes = 60,
        [Int]$StepSeconds = 30,
        [Switch]$SkipCertificateCheck
    )
    $end   = (Get-Date -AsUTC)
    $start = $end.AddMinutes(-$Minutes)
    $url = "$($PrometheusUrl.AbsoluteUri.TrimEnd('/'))/api/v1/query_range"
    $params = @{
        query = $Query
        start = $start.ToString('yyyy-MM-ddTHH:mm:ssZ')
        end   = $end.ToString('yyyy-MM-ddTHH:mm:ssZ')
        step  = "${StepSeconds}s"
    }
    $qs = ($params.GetEnumerator() | ForEach-Object {
        "{0}={1}" -f [uri]::EscapeDataString($_.Key), [uri]::EscapeDataString($_.Value)
    }) -join '&'
    $r = Invoke-RestMethod -Uri "${url}?${qs}" -Method Get -TimeoutSec 30 `
            -SkipCertificateCheck:$SkipCertificateCheck
    if ($r.status -ne 'success') { throw "Prometheus error: $($r | ConvertTo-Json -Compress)" }
    foreach ($s in $r.data.result)
    {
        [pscustomobject]@{
            metric = $s.metric
            values = $s.values | ForEach-Object {
                [pscustomobject]@{
                    timestamp = ([System.DateTimeOffset]::FromUnixTimeSeconds([long]$_[0])).UtcDateTime
                    value     = [double]$_[1]
                }
            }
        }
    }
}
```

Usage:

```powershell
$universe = Invoke-YbaRequest @Yba -Endpoint "/api/v1/customers/$($Yba.CustomerId)/universes/$uni"
$prefix   = $universe.universeDetails.nodePrefix

$query = @"
sum(avg_over_time(rpc_irate_rps{service_type="SQLProcessor", node_prefix="$prefix",
server_type="yb_cqlserver", service_method=~"SelectStmt|InsertStmt|UpdateStmt|DeleteStmt|OtherStmts|Transaction"}[30s])) by (service_method)
"@

Invoke-YbaPromQuery -PrometheusUrl 'http://yba.internal:9090' -Query $query -Minutes 15
```

## YBA proxy alternative (auth-gated, dashboard-equivalent)

If you cannot reach `:9090` directly (firewall / Kubernetes-internal), YBA fronts a pre-cooked metrics API at `POST /api/v1/customers/{cid}/metrics`. It accepts a list of *dashboard metric names* (not raw PromQL) and returns the same shape the YBA UI panels render.

```python
yba_request(**yba, method="POST",
    endpoint=f"/api/v1/customers/{cid}/metrics",
    payload={
        "start": int((dt.datetime.now(dt.timezone.utc) - dt.timedelta(minutes=15)).timestamp()),
        "end":   int(dt.datetime.now(dt.timezone.utc).timestamp()),
        "metrics": ["cql_server_rpc_per_second", "cql_sql_latency"],
        "nodePrefix": prefix,
    })
```

Discover the available metric names via `GET /api/v1/metrics_list` or by inspecting the `metrics` payload that the YBA UI sends from the browser dev tools. Use this surface only when you need parity with the UI; for any new analysis use direct PromQL on `:9090`.

## Anti-patterns

| Anti-Pattern | Consequence | Do Instead |
|---|---|---|
| Hard-coding `node_prefix` from a different universe | Empty results | Always read it from `GET /universes/{uni}` → `universeDetails.nodePrefix`. |
| Building the Kubernetes pod regex by hand | Misses pods after edits / scale-out | Derive from `universeDetails.nodeDetailsSet[].cloudInfo.kubernetesPodName`, and read it again after an edit. |
| Using `rate(...)` over windows shorter than 2× the scrape interval | Empty or noisy series (default scrape is 10–30 s) | Use windows of `30s` or longer; `1m` is a safe default. |
| Querying the dashboard proxy when you actually need PromQL | Forced to use UI's metric names; no ad-hoc filters | Query `:9090` directly. |
| Exposing `:9090` publicly | Prometheus has no auth | Keep it on a private network, or front it with the YBA proxy / a reverse proxy. |
