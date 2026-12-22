# Cybersecurity Portfolio

Welcome to my hands-on cybersecurity and network engineering portfolio.

I am an experienced network and telecommunications engineering professional with a background in network design, operations and service assurance. My portfolio demonstrates practical expertise in network automation, AIOps, observability, Identity and Access Management (IAM), security monitoring, incident response, phishing detection, network traffic triage, and cybersecurity operations.

## Featured Project - AI-NOC-SOC v1.0 Command Center

**Project status: Technical lab acceptance completed | December 22, 2026**

An integrated AI-enabled Network and Security Operations Center laboratory demonstrating modern infrastructure observability, network performance monitoring, automated incident correlation, operational resilience and locally hosted artificial intelligence.

### Key Technologies

- Grafana and Grafana Image Renderer
- Prometheus, Node Exporter and Blackbox Exporter
- NetAlertX
- Wazuh and OpenSearch
- Ubuntu Linux and Docker
- VMware ESXi
- OPNsense, WireGuard and nftables
- Python, SQLite, JSON and JSONL
- Ollama and Qwen 2.5 (1.5B)
- Linux systemd automation and PromQL

### Project Accomplishments

- Six operational Grafana dashboards and unified NOC/SOC Command Center
- Fifteen previously validated infrastructure and network metrics
- Secure API integration and credential rotation
- Network availability and performance monitoring
- Automated webhook ingestion and duplicate event detection
- Python-based incident correlation and SQLite incident lifecycle tracking
- Separation of test and operational incident records
- Custom Prometheus incident metrics exported to Grafana
- Local AI-assisted incident reporting with mandatory human review
- Automated incident processing and reporting through systemd timers
- AI reporter connectivity failure isolation and recovery
- Least-privilege service account access and restricted file permissions
- Dashboard backup and recovery testing
- SHA-256 verification of project evidence and isolated application backup restoration

### Final Project Acceptance Results

| Validation metric | Final result |
| --- | --- |
| Prometheus monitoring targets | 11/11 responding |
| Test notifications processed | 10 |
| Test alert events processed | 22 |
| Unique test alert instances | 12 |
| Total test incidents | 6 |
| Open historical test incidents | 2 |
| Resolved test incidents | 4 |
| Stored operational incidents | 0 |
| Final alert firing-to-resolution test | 330-second recorded interval |
| Automated incident correlation | PASS |
| AI reporter failure isolation and recovery | PASS |
| AI reporter recovery run | 1 report generated; exit code 0 |
| Restored backup file checksums | 26/26 PASS |
| SQLite database integrity | PASS |
| Foreign key violations | 0 |
| Isolated application backup restoration | PASS |
| Evidence-based AI root cause accuracy | Known limitation |

### Network Architecture

![AI-NOC-SOC Network Architecture](AI-NOC-SOC/architecture/architecture.png)

The custom incident pipeline receives Grafana alert notifications, normalizes and deduplicates events, correlates incidents in SQLite, and publishes incident metrics to Prometheus. A separate read-only reporting process produces local AI advisories. NetAlertX and Wazuh provide parallel discovery and security visibility; direct event integration from those systems into the custom incident pipeline has not been validated.

### Incident Management Workflow

![AI-NOC-SOC Incident Management Workflow](AI-NOC-SOC/architecture/workflow.png)

### AI Governance and Operational Safety

AI-generated recommendations are advisory and require human review and verification against available network evidence. Autonomous network remediation is not enabled.

The final acceptance test exposed an unsupported model inference about a network interface driver. Report generation and recovery were validated, but evidence-grounded root cause analysis remains a known limitation to address before integrating real network devices.

The final live acceptance alert was a test alert, and the operational-classified interface failure was simulated in a separate staging database. The verified recovery covered the application backup package, not a full virtual machine or complete monitoring-stack restoration.

### Project Resources

**Final v1.0 Documentation**

- [AI-NOC-SOC Project README](AI-NOC-SOC/README.md)
- [Project Completion Report (PDF)](AI-NOC-SOC/docs/AI-NOC-SOC-v1.0-Project-Completion-Report.pdf)
- [Executive Summary (PDF)](AI-NOC-SOC/docs/AI-NOC-SOC-v1.0-Executive-Summary.pdf)
- [Operations and Recovery Runbook](AI-NOC-SOC/docs/operations.md)
- [Final Technical Validation](AI-NOC-SOC/docs/validation.md)
- [Network Architecture Diagram](AI-NOC-SOC/architecture/architecture.png)
- [Incident Management Workflow](AI-NOC-SOC/architecture/workflow.png)
- [Prometheus Query Examples](AI-NOC-SOC/examples/incident-queries.promql)

**Implementation and Historical Documentation (Phase 5.11)**

- [Original Architecture Diagram](AI-NOC-SOC/architecture/AI-NOC-SOC-Architecture.png)
- [Implementation Guide](AI-NOC-SOC/docs/IMPLEMENTATION.md)
- [Validation Report](AI-NOC-SOC/docs/VALIDATION.md)
- [Security Hardening](AI-NOC-SOC/docs/SECURITY.md)
- [Backup and Recovery](AI-NOC-SOC/docs/RECOVERY.md)
- [Dashboard Evidence](AI-NOC-SOC/evidence/)
- [Phase 5.11 Project Completion Sheet (PDF)](AI-NOC-SOC/docs/AI-NOC-SOC-Phase-5.11-Completion.pdf)

### Future Development - Phase 6 (Planned)

Nokia SR Linux Data Center Fabric and AIOps Integration, building on prior Nokia network operations experience:

- Containerlab network simulation and spine-leaf switching architecture
- BGP underlay and EVPN/VXLAN overlay networking
- gNMI streaming network telemetry
- Integration with Prometheus, Grafana and the AI-NOC-SOC incident pipeline
- Evidence-based AI incident diagnostics and event-driven network automation
- Exploration of Nokia EDA

## Portfolio Projects

| Project | Focus | Status |
| --- | --- | --- |
| [AI-NOC-SOC](AI-NOC-SOC/) | AIOps, observability, Prometheus, Grafana, Python automation, incident correlation and local AI reporting | v1.0 lab acceptance complete - December 22, 2026 |
| [IAM Lab](IAM-Lab/) | Active Directory, RBAC, delegated administration, Group Policy, identity security assessment, and security auditing | Lab projects documented |
| [SOC Lab](SOC-Lab/) | Wazuh monitoring, Windows security events, file integrity monitoring, alert investigation, and incident response | Lab exercises documented |
| [Phishing Email Analyser](Phishing-Email-Analyser/) | Privacy-first, browser-based phishing detection with explainable risk scoring and security recommendations | Production v1.1 - educational use |
| [Network Traffic Triage Tool](Network-Traffic-Triage-Tool/) | Wireshark CSV analysis, network traffic statistics, and explainable rule-based security alerts | Phase 3 complete - 32/32 automated tests passed |

## Phishing Email Analyser

A static HTML, CSS, and JavaScript web application designed to analyse pasted suspicious email content locally in the visitor's browser. It looks for social-engineering pressure, credential requests, suspicious links and attachments, and email authentication failures when relevant headers are provided.

The application reports a 0–100 heuristic risk score, explains the indicators found, and offers practical next steps. It does not require accounts, a database, a backend, or external AI services. **Risk scores are educational indicators, not definitive proof that an email is safe or malicious.**

**[Launch the live Phishing Email Analyser](https://jr6793108.github.io/Cybersecurity/Phishing-Email-Analyser/)**

[View the application source and setup instructions](Phishing-Email-Analyser/README.md)

## Network Traffic Triage Tool

A privacy-first, browser-based network traffic analysis application built with HTML, CSS, and JavaScript. The tool imports Wireshark-exported CSV packet lists, validates and previews packet records, and presents a dashboard of protocol distribution, traffic volume, and top source and destination hosts.

Phase 3 adds explainable, rule-based alerts for high traffic volume, ICMP and DNS bursts, destination sweeps, and potential port scans. The tool includes three fictional demonstration datasets and a browser-based regression suite with **32 of 32 tests passing**. Packet data is processed locally in the browser without a backend upload.

**[Launch the live Network Traffic Triage Tool](https://jr6793108.github.io/Cybersecurity/Network-Traffic-Triage-Tool/)**

[Run the Phase 3 automated tests](https://jr6793108.github.io/Cybersecurity/Network-Traffic-Triage-Tool/tests/index.html) · [View the project documentation](Network-Traffic-Triage-Tool/README.md)

**Educational-use note:** Alerts are heuristic observations, not proof of malicious activity; an absence of alerts does not establish that traffic is safe.

## IAM & SOC Lab Network Architecture

This architecture illustrates my VMware ESXi-based cybersecurity lab environment, integrating Identity and Access Management (IAM) infrastructure with Security Operations Center (SOC) monitoring. The environment includes OPNsense firewall segmentation, Active Directory, isolated internal networking, a Wazuh SOC server, and Windows endpoint security monitoring.

![IAM & SOC Lab Network Architecture](IAM-Lab/Architecture/Cybersecurity-Lab-Network-Architecture.png)

The [IAM Lab](IAM-Lab/) supports hands-on exercises in identity lifecycle management, RBAC, delegated administration, Group Policy, and security auditing. The [SOC Lab](SOC-Lab/) extends the environment with Windows security event monitoring, file integrity monitoring, security alert investigation, and incident response exercises.

## Technical Skills

### Network Engineering and Operations

TCP/IP, network troubleshooting, infrastructure monitoring, BGP, MPLS, L3VPN, VRF, FRRouting, Containerlab, network availability and performance management.

### AIOps and Observability

Grafana, Grafana Image Renderer, Prometheus, PromQL, Node Exporter, Blackbox Exporter, NetAlertX, Ollama, Qwen 2.5, AI-assisted incident reporting, automated incident correlation and operational resilience.

### Automation and Development

Python, SQLite, SQL, PowerShell, Bash, systemd, REST APIs, JSON, JSONL, HTML, CSS, JavaScript, Git and GitHub.

### Cybersecurity and Identity Management

Active Directory, RBAC, identity lifecycle management, Windows security auditing, Wazuh, security event monitoring, incident response, phishing analysis, Wireshark CSV interpretation, network traffic triage and security alert investigation.

### Infrastructure and Virtualization

Ubuntu Linux, Windows Server, VMware ESXi, Docker, OPNsense, WireGuard, nftables, backup and recovery, service hardening and least-privilege access.

## Career Focus

I am pursuing opportunities that leverage my telecommunications and network engineering experience while incorporating modern network automation, cloud infrastructure, cybersecurity and AI-enabled operations.

Target roles include:

- Senior Network Engineer
- Network Automation Engineer
- AIOps Engineer
- Network Observability Engineer
- Cloud Operations Engineer
- Infrastructure Engineer
- Network Security Engineer
- Cybersecurity Operations Engineer
- SOC Engineer
- Identity and Access Management Analyst
