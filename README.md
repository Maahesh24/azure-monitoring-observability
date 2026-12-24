# 📊 Azure Monitoring & Observability

> Practical observability for Azure workloads — Azure Monitor metrics, Log Analytics **KQL** queries, alert rules and a dashboard layout you can recreate in the Azure Portal.

![Azure](https://img.shields.io/badge/Azure_Monitor-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white) ![KQL](https://img.shields.io/badge/KQL-Log_Analytics-blue?style=for-the-badge)

## 🗺️ Observability Flow
```mermaid
flowchart LR
    A[AKS / App Service / VM] --> B[Diagnostic settings]
    B --> C[Log Analytics Workspace]
    A --> D[Azure Monitor Metrics]
    C --> E[KQL Queries]
    E --> F[Workbooks / Dashboard]
    D --> G[Metric Alerts]
    E --> H[Log Alerts]
    G & H --> I[Action Group: email / Teams / webhook]
```

## 🛠️ Tech Stack
Azure Monitor · Log Analytics · KQL (Kusto Query Language) · Application Insights · Azure Workbooks / Dashboards · Action Groups

## ✨ Features
- Ready-to-run KQL: failed requests, slow requests (p95), container restarts, CPU/memory, Azure Activity Log changes
- Alert rule catalogue with thresholds, evaluation windows and severity (`alerts/alert-rules.md`)
- Dashboard layout: golden signals (latency, traffic, errors, saturation)
- Cost-aware retention notes for Log Analytics tables

## 📁 Structure
```text
kql/queries.kql          # copy-paste KQL library
alerts/alert-rules.md    # alert thresholds + action groups
dashboard/README.md      # workbook/dashboard tile layout
```

## ▶️ How to Run
1. Create a Log Analytics workspace; enable **diagnostic settings** on your AKS/App Service/VM to send logs + metrics there.
2. Open **Log Analytics → Logs**, paste a query from `kql/queries.kql`, run it.
3. Pin results to a dashboard or save as a Workbook (layout in `dashboard/README.md`).
4. Create alerts from `alerts/alert-rules.md` and attach an Action Group.

> ⚠️ Portfolio / reference project — apply it to your own Azure subscription; watch Log Analytics ingestion costs.

## 🎯 Interview Talking Points
- Metrics vs logs vs traces; when to alert on each
- KQL `summarize`, `bin()`, `percentile()` and join patterns
- Alert fatigue: thresholds, evaluation frequency, auto-resolve, severity routing
- Golden signals / RED & USE methods for dashboard design

## 👤 Author
**Mahesh Potdar** — Azure DevOps Engineer · [GitHub](https://github.com/Maahesh24)
