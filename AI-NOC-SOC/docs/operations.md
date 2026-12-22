# Operations and recovery runbook

## Routine checks (Ubuntu host, authorized operator)
Run commands individually; never paste example results as commands.
```bash
sudo systemctl is-active noc-webhook.service noc-incident-exporter.service noc-correlator.timer noc-incident-reporter.timer
sudo systemctl list-timers --all 'noc-*' --no-pager
sudo systemctl show noc-correlator.service noc-incident-reporter.service -p Id -p Result -p ExecMainStatus
curl -fsS http://127.0.0.1:3000/api/health
curl -fsS http://127.0.0.1:9086/metrics
curl -fsS http://127.0.0.1:11434/api/version
sudo docker exec prometheus promtool query instant http://127.0.0.1:9090 'count(up)'
sudo docker exec prometheus promtool query instant http://127.0.0.1:9090 'sum(up)'
```
Scheduled jobs are oneshot services; inactive between runs may be normal. Inspect the last result and the active timer. Compare the two Prometheus queries; investigate discrepancies, not just absolute target totals.

## Troubleshooting
| Symptom | Check / action |
|---|---|
| Dashboard count unchanged | Verify alert state, contact point, webhook log, correlator journal, exporter metrics, then Prometheus scrape. Do not inject operational fixtures into the live DB. |
| Failure in reporter | Check local Ollama and reporter journal. Preserve nonzero failure visibility. Do not enable autonomous remediation. |
| Permission denied running find as service user in personal home | First change to a traversable directory such as /tmp. Do not broaden service permissions. |
| UID precondition error saving dashboard | Use the canonical dashboard UID and reload the current dashboard; preserve dashboard changes separately if needed. Do not delete a dashboard without reviewing dependencies. |
| Backup comparison shows only files in each side | Inspect archive parent directory nesting and compare corresponding roots. |

```bash
sudo journalctl -u noc-correlator.service -n 50 --no-pager
sudo journalctl -u noc-incident-reporter.service -n 50 --no-pager
sudo journalctl -u noc-webhook.service -n 50 --no-pager
```

## Recovery strategy
1. Keep private application archives mode 0600 and ensure an encrypted off-host copy with access control. Create a fresh SQLite-consistent backup, not an uncontrolled copy of a busy database.
2. Identify the exact selected archive. Inspect its listing and extract only trusted archives into a new, private directory; never extract over live paths.
3. Locate the nested backup directory containing SHA256SUMS, configs, database, evidence, security and systemd. Within that directory run `sha256sum -c SHA256SUMS`. Compare with the known original if retained.
4. Open the recovered database read-only. Verify `PRAGMA integrity_check` and `PRAGMA foreign_key_check`; compare incident row counts against the recorded backup baseline. For the v1.0 accepted snapshot this was 10/22/12/6, 2 open, 4 resolved, 0 operational.
5. For a real service recovery, first take a fresh rollback snapshot and plan a maintenance window. Review restored service units, permissions and dependencies. Do not blindly import a full nftables ruleset or overwrite Docker-managed rules. Restore only reviewed files to a separate test environment, validate services, then plan any live cutover.
6. Separately back up Grafana data/provisioning, Docker compose and persistent volumes, webhook JSONL history, model configuration, Wazuh/NetAlertX state and VM recovery assets. These are not covered by the verified application package. Full-stack recovery remains a separate test.

## Operational boundaries
No real production incidents were processed during acceptance. Do not treat AI text as authoritative. Require evidence for root cause, retain human review, and never apply unverified suggestions to network devices.
