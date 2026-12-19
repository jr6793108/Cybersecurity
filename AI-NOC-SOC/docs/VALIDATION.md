# Operational acceptance report

**Lab baseline:** December 18, 2026 | **Status:** Phase 5.9 and 5.10 functional baseline accepted; documented scope below.

| Test | Observed evidence | Result |
|---|---|---|
| Host capacity | ~11 GiB RAM; 8.1 GiB available; root filesystem 24% used in df snapshot | Pass |
| Container status | Grafana, renderer, Node Exporter, Prometheus and NetAlertX running; renderer/NetAlertX healthy | Pass |
| Security services | Wazuh manager, indexer, dashboard, Filebeat and firewall active | Pass |
| Grafana health | Database OK; version 13.3.2 | Pass |
| Prometheus | Healthy and ready; both scrape targets up | Pass |
| Metric availability | 15 selected metric names returned series | Pass |
| Direct access | SSH reachable; 3000, 8081, 9090, 9100, 9200, 20211, 20212 unreachable from tested Windows client | Pass for tested path |
| Firewall | Dedicated service enabled and active; non-loopback API drop rule present | Configuration verified; packet counter did not increase in this test |
| Tunnel UI | Grafana, NetAlertX UI and Prometheus displayed through local access | Pass |
| Recovery import | Network Performance restore-test copy displayed live interface and bandwidth data | Pass for observed panels |
| Phase 5.9 integrity | 12 evidence files verified | Pass |
| Command Center | Two tabs, live infrastructure/network panels, five navigation links; recovery copy excluded | Pass |
| Phase 5.10 integrity | 8 JSON + 3 PNG, all hashes verified | 11/11 |
| Latest export | Both tab names and five selected content strings found in JSON | 7/7 |

## Observed values (point-in-time, not guarantees)

- Device inventory: 5 online, 0 offline.
- CPU approximately 2–3%, memory 31–32%, root filesystem gauge 27% in final dashboard captures (different calculation from df).
- Interface up, virtual link speed 10 Gb/s, MTU 1500 bytes.
- Network errors and drops displayed as zero in the shown time ranges.

## Selected metric inventory

`node_cpu_seconds_total`, `node_memory_MemAvailable_bytes`, `node_filesystem_avail_bytes`, `node_disk_io_time_seconds_total`, `node_network_up`, `node_network_speed_bytes`, `node_network_mtu_bytes`, receive/transmit bytes, packets, errors and drops totals.

## Limitations

Content checks confirm strings, not complete structural or behavioral equivalence. Hashes establish byte integrity against the local manifest, not authenticity or independent recovery. The latest NOC/SOC image was checksum-verified but not visually reviewed by the report author. No off-host disaster recovery, alert-notification delivery, sustained load test, or comprehensive security assessment has been demonstrated. Additional nonessential collector issues remain outside the selected metric checks.

## Phase 5.11.1 - Credential Rotation Acceptance

Completion date: December 18, 2026

| Validation | Result |
|---|---|
| Protected credential backup | PASS |
| Replacement API token generated | PASS |
| New token authentication | HTTP 200 |
| Previous token authentication | HTTP 403 |
| GraphQL data retrieval | PASS |
| NetAlertX container health | Healthy |
| Grafana Infinity integration | PASS |
| Command Center functionality | PASS |
| Persistent firewall service | Active / Enabled |
| External API connectivity | Unreachable from test client |
| Credential file permissions | 0600 |
| Security evidence SHA-256 verification | PASS |

Credential rotation was completed successfully, and the
Command Center integration was restored.

The firewall rule was verified. Its packet counter did
not increase during the external connectivity test.