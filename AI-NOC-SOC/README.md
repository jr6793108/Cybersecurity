# AI-NOC-SOC v1.0 | AI-assisted network operations laboratory

**Jerry Ruiz | Technical acceptance: December 22, 2026**

A hands-on Ubuntu 24.04 LTS / VMware-based observability and incident-management lab combining network monitoring, security visibility, Python automation and local AI inference. Builds on telecommunications and NOC engineering experience.

## Architecture
![Logical architecture](architecture/architecture.png)

Prometheus collects metrics, Grafana evaluates alerts and sends firing/resolved notifications to a local webhook. Python normalizes and deduplicates events, correlates alert identities into SQLite incidents, and exports incident counts to Prometheus. A separate read-only reporter generates JSON advisories using Ollama and Qwen 2.5 1.5B. NetAlertX device discovery and Wazuh SOC monitoring operate alongside the custom pipeline; direct event integration from those systems is not verified.

![Incident workflow](architecture/workflow.png)

## Acceptance evidence
| Metric | Observed |
|---|---:|
| Prometheus scrape targets up | 11/11 |
| Test notifications | 10 |
| Test alert records | 22 |
| Unique test alert instances | 12 |
| Test incidents | 6 |
| Open historical test incidents | 2 |
| Resolved test incidents | 4 |
| Live operational incidents | 0 |
| Restored file checksums | 26/26 |
| Restored DB foreign key violations | 0 |

The final live **test** incident fired at 15:11:00 CST and resolved at 15:16:30 CST on December 22 (330 s recorded interval). Staging separately exercised a simulated interface-down incident (180 s interval), report generation, an isolated connectivity failure and recovery (11.623 s service runtime on the observed recovery run). No real switch failure was injected. The restored package matched the private source copy and passed SQLite checks.

## Security and reliability
- Dedicated service identities, restricted database/report permissions and webhook read-only access for the correlator.
- Core service endpoints were observed bound to loopback. Remote TCP negative tests were observed; their results alone do not isolate firewall from routing.
- 60-second correlation and 120-second reporting schedules; advisory-only AI, no automatic device changes.
- The final model guessed an unsupported driver root cause. Human review is mandatory; richer network evidence and stronger grounding are future improvements.
- Backup extraction and database recovery verified; full VM and complete observability-stack recovery not demonstrated.

## Documentation
- [Operations and recovery runbook](docs/operations.md)
- [Technical validation and limitations](docs/validation.md)
- [Reference PromQL queries](examples/incident-queries.promql)
- [Career portfolio text](docs/career.md)

## Scope and next steps
This repository package is documentation plus sanitized query examples, **not a turnkey deployment**. Original server scripts, credentials, event history, firewall dump, databases and recovery archive are intentionally excluded. Review and sanitize your own configuration files separately before publishing.

Next project: inspect the existing Containerlab topology, build a Nokia SR Linux spine-leaf EVPN/VXLAN fabric, collect gNMI telemetry and integrate switch evidence into AIOps.
