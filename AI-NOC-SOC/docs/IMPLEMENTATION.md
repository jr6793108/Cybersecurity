# Implementation and architecture notes

Baseline: December 18, 2026. This is a record of the implemented lab and a verification runbook, not a fresh-install script. Versions below reflect the lab evidence, not a recommendation to install a particular release.

## Build sequence

1. Reuse the existing ESXi IAM/SOC network, OPNsense segmentation, WireGuard access and Ubuntu 24.04 LTS SOC host.
2. Deploy NetAlertX for asset discovery. Integrate the authenticated device API into Grafana through Infinity. Restrict the UI to loopback and protect the API from non-loopback traffic using a persistent nftables service.
3. Retain Wazuh manager, indexer, dashboard and Filebeat. Connect Grafana's OpenSearch data source to the indexer using a read-only identity and CA trust.
4. Deploy Grafana in Docker (observed version 13.3.2). Use SSH local forwarding for administrative browser access. Verify the health API.
5. Deploy Prometheus and Node Exporter as local services. Configure the exporter and Prometheus self-scrape as scrape targets (15-second interval, 10-second timeout observed). Validate selected CPU, memory, filesystem, disk and network metrics.
6. Build infrastructure, storage and network performance dashboards using the Prometheus source.
7. Deploy a separate Grafana Image Renderer container, keep its HTTP service on loopback and configure matching secret tokens on Grafana and renderer. Set a reachable internal Grafana callback URL. The lab applied a 2 GiB memory cap and two-CPU limit to the renderer. Pin the tested image digest in a private deployment record; do not publish secret-bearing settings.
8. Consolidate the Command Center into two tabs. Add the navigation tag to the five operational dashboards; exclude the separate recovery-test dashboard.
9. Export JSON and capture PNGs, validate hashes, test a recovery import and maintain baseline evidence.

## Read-only verification commands (on the Linux host)

```bash
sudo docker ps --format 'table {{.Names}}\t{{.Status}}'
sudo docker stats --no-stream
for svc in wazuh-manager wazuh-indexer wazuh-dashboard filebeat ai-noc-soc-firewall.service; do
  printf '%s: ' "$svc"; systemctl is-active "$svc"
done
curl -fsS http://127.0.0.1:3000/api/health
curl -fsS http://127.0.0.1:9090/-/healthy
curl -fsS http://127.0.0.1:9090/-/ready
curl -fsS http://127.0.0.1:9090/api/v1/targets
curl -fsSG http://127.0.0.1:9090/api/v1/query --data-urlencode 'query=up'
sudo ss -lntp
sudo nft list table inet ai_noc_soc
```

## Troubleshooting

| Symptom | Local check / action |
|---|---|
| Browser cannot connect directly | Confirm VPN, SSH and approved loopback tunnel. Do not expose monitoring ports as a workaround. |
| Prometheus no data | Check target health, metric name, labels and time range; confirm the exporter is running. |
| NetAlertX/API unauthorized | Verify the configured token privately and confirm the data source uses the matching credential. Never echo token values into logs or screenshots. |
| Wazuh panels empty | Check manager/indexer/Filebeat and data-source connectivity, index pattern and time range. |
| Renderer export fails | Check renderer health, effective server/callback addresses, matching authentication and memory limits. Review logs privately. |
| Wrong tab in rendered output | Select desired tab, wait for panels to load, verify image; use redacted screenshots if the renderer selects another tab. |
| Restore import has no data | Verify matching data source UIDs/permissions and queries; use a new dashboard UID to avoid overwriting live dashboards. |

References: [Grafana image rendering](https://grafana.com/docs/grafana/latest/setup-grafana/image-rendering/), [Grafana dashboard import](https://grafana.com/docs/grafana/latest/visualizations/dashboards/build-dashboards/import-dashboards/).
