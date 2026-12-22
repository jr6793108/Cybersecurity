# Technical validation and known limitations

Evidence basis: user-supplied terminal and Grafana screenshots and code excerpts during lab implementation, December 2026. Acceptance records are not independent production certification.

- Live pipeline: baseline 8 notifications, 20 event rows, 11 instances and 5 test incidents. Final alert raised one incident, then resolved the same incident ID. Final totals 10, 22, 12, 6; two historical incidents remain open, four resolved.
- Staging: one synthetic operational-classified network-interface-down alert, subsequently resolved. Isolated from live operational data.
- Ingestion: replay of 8 historical notifications skipped 8 duplicate hashes and inserted no alert rows; current implementation reads a JSONL stream and uses transactional SQLite.
- Correlation: identity uses source, fingerprint and start; grouping by source/name/start. Separate scope flags; not topology-aware or general root-cause correlation. Exact timestamp identity and event ordering assumptions constrain generalization.
- Reporting: local Qwen 2.5 1.5B via Ollama, JSON advisor, human review flag, existing report skipped on replay. Test service private network simulated endpoint unavailability; exit 1, no completed report. Surrounding monitoring checks passed. Recovery with host connectivity produced one report and exit 0 (11.623 s service runtime). Not a full real Ollama outage or peak performance benchmark.
- Quality: observed model asserted driver configuration issue without diagnostic evidence. Fail for evidence-grounded root cause; accept advisory generation for lab only. Improve prompt and evidence inputs, handle errors explicitly, test unknown cases before real devices.
- Monitoring: Grafana 13.3.2 healthy, Ollama API reported 0.40.25, Prometheus count(up)=sum(up)=11. These are point-in-time observations, not uptime SLA.
- Security: loopback listeners observed for Grafana, Prometheus, node exporter, webhook, incident exporter and Ollama; correlator read but not write access to webhook file; database 0600, report directory 0700; service timers active/enabled. Negative remote tests cannot independently prove firewall policy. No broad production security benchmark.
- Backup: root-restricted application tar.gz, 26 checksum entries; isolated extraction, source comparison, all hashes, integrity check and zero FK violations; exact records restored. Does not prove service reinstallation or full VM disaster recovery.
- Resource snapshot: about 11 GiB RAM, 8.2 GiB available; disk 145G total, 96G available; low load. Not peak capacity planning.
