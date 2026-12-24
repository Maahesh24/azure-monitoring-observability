# Azure Monitor Alert Rules

| Alert | Signal | Threshold | Window / Frequency | Severity |
|---|---|---|---|---|
| High error rate | Log (AppRequests) | Error rate > 5% | 15m / 5m | Sev 2 |
| Slow requests | Log (AppRequests p95) | p95 > 2000 ms | 15m / 5m | Sev 3 |
| AKS node CPU | Metric | CPU > 80% | 15m / 5m | Sev 2 |
| AKS node memory | Metric | Memory > 85% | 15m / 5m | Sev 2 |
| Container restarts | Log (KubePodInventory) | Restarts > 3 in 1h | 1h / 15m | Sev 3 |
| App Service 5xx | Metric Http5xx | > 10 in 5m | 5m / 1m | Sev 2 |
| Availability | Availability test | Failed locations >= 2 | 5m | Sev 1 |

## Action Groups
- **Sev 1-2:** email + Teams/webhook to on-call
- **Sev 3-4:** email to team distribution list
- Enable auto-resolve where supported; add runbook link in alert description.

## Example log alert query (error rate)
```kusto
AppRequests
| where TimeGenerated > ago(15m)
| summarize Total = count(), Errors = countif(Success == false)
| extend ErrorRatePct = 100.0 * Errors / Total
| where ErrorRatePct > 5
```
