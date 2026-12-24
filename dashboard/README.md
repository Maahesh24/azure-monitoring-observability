# Dashboard / Workbook Layout

Recreate in Azure Portal: **Monitor -> Workbooks** or pin Log Analytics results to an Azure Dashboard.

## Row 1 — Golden signals
| Tile | Source | Query / Metric |
|---|---|---|
| Traffic | AppRequests | requests per 5m (KQL #3) |
| Errors | AppRequests | error rate % (KQL #3) |
| Latency | AppRequests | p95 duration (KQL #2) |
| Saturation | AKS metrics | node CPU / memory % |

## Row 2 — Platform health
- AKS pod restarts by namespace (KQL #4)
- Top CPU containers (KQL #5)
- Failed requests by operation (KQL #1)
- Exceptions by type (KQL #7)

## Row 3 — Change & audit
- Azure Activity Log changes (KQL #6)
- Active alerts by severity

**Tips:** set dashboard time range parameter (1h / 6h / 24h), auto-refresh 5m, and share the Workbook with the team.
