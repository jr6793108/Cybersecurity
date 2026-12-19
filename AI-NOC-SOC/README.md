# AI-NOC-SOC | Network and Security Operations Lab

**Jerry Ruiz | Hands-on engineering portfolio | Baseline: December 18, 2026**

A self-managed, integrated network and security operations lab that brings asset discovery, host telemetry and security events into a unified Grafana Command Center. This extends my VMware-based IAM and Wazuh SOC lab and applies my network engineering and service operations experience to modern observability.

## Architecture

![AI-NOC-SOC logical architecture](architecture/AI-NOC-SOC-Architecture.png)

The diagram intentionally omits addresses, credentials and infrastructure identifiers. It illustrates logical data flows rather than every physical connection.

## Technology stack

| Component | Role |
|---|---|
| VMware ESXi / Ubuntu 24.04 LTS | Virtualized Linux lab platform |
| OPNsense / WireGuard / SSH | Controlled remote administrative access |
| NetAlertX | Network asset discovery and availability |
| Wazuh / Wazuh Indexer / Filebeat | Security event collection and indexing |
| Prometheus / Node Exporter | Host and network telemetry |
| Grafana / Infinity / OpenSearch data source | Unified visualization |
| Grafana Image Renderer | Dashboard evidence exports |
| Docker / nftables / systemd | Service deployment and access controls |

## Command Center

Two operational views: **Network and Security Operations** and **Infrastructure and Network Performance**. The Command Center links to five operational dashboards using a dedicated navigation tag, excluding recovery-test dashboards.

| Dashboard | Purpose |
|---|---|
| Command Center | Unified NOC/SOC and infrastructure overview |
| Infrastructure Operations | Host CPU, memory and resource health |
| Network Operations | Asset inventory and connectivity |
| Network Performance | Interface status, link speed, MTU, throughput, utilization, packet rates, errors and drops |
| Security Operations | Alerts, severity and security event trends |
| Storage Operations | Filesystem and disk telemetry |

## Demonstrated results

- Five Docker services running; Wazuh services, Filebeat and the dedicated firewall service active at acceptance.
- Two Prometheus scrape targets healthy, with 15 of 15 selected metrics available.
- Five discovered assets online at the time of the dashboard capture.
- Linux interface operational; zero interface errors and drops displayed over the selected capture range.
- Eight JSON exports and three PNG evidence files passed SHA-256 verification (11/11); includes historical Command Center copies.
- Latest Command Center JSON passed seven content-presence checks.
- Network Performance dashboard imported into an isolated recovery folder and displayed live metrics.

## Documentation

- [Implementation and architecture notes](docs/IMPLEMENTATION.md)
- [Operational acceptance report](docs/VALIDATION.md)
- [Security controls and boundaries](docs/SECURITY.md)
- [Backup and recovery](docs/RECOVERY.md)
- [Project completion sheet](docs/AI-NOC-SOC-Phase-5.11-Completion.pdf)

## Scope and next steps

This is a lab implementation, not a production SLA or penetration test. The 10 Gb/s link indication refers to the virtual interface, not measured Internet capacity. Full off-host recovery and restoration of the latest Command Center are pending. Alert delivery, WAN probes, Python automation and AI-assisted operations are future milestones; the current name reflects the project roadmap, not an implemented AI capability.

Raw exports, logs and deployment secrets are intentionally excluded from this publication package.

## Credential Lifecycle Management

Completed a controlled API credential rotation,
including protected credential storage, service
recreation, authentication validation, Grafana
integration recovery, and post-change security testing.

The replacement credential was accepted and the
previous credential was rejected.