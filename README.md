# Cybersecurity Portfolio

Welcome to my hands-on cybersecurity engineering portfolio.

I am an experienced network and telecommunications engineering professional developing practical expertise in Identity and Access Management (IAM), security monitoring, incident response, phishing detection, network traffic triage, and cybersecurity operations.

## Featured Project - AI-NOC-SOC Command Center

An integrated Network and Security Operations lab
demonstrating modern infrastructure observability,
network performance monitoring, security event
correlation and operational resilience.

### Key Technologies

- Grafana and Grafana Image Renderer
- Prometheus and Node Exporter
- NetAlertX
- Wazuh and OpenSearch
- Ubuntu Linux and Docker
- VMware ESXi
- OPNsense, WireGuard and nftables

### Project Accomplishments

- Six operational Grafana dashboards
- Unified NOC/SOC Command Center
- 15 validated infrastructure and network metrics
- Secure API integration and credential rotation
- Network availability and performance monitoring
- Dashboard backup and recovery testing
- SHA-256 verification of project evidence

![AI-NOC-SOC Architecture](AI-NOC-SOC/architecture/AI-NOC-SOC-Architecture.png)

**Project Resources**

- [AI-NOC-SOC Project](AI-NOC-SOC/README.md)
- [Implementation Guide](AI-NOC-SOC/docs/IMPLEMENTATION.md)
- [Validation Report](AI-NOC-SOC/docs/VALIDATION.md)
- [Security Hardening](AI-NOC-SOC/docs/SECURITY.md)
- [Backup and Recovery](AI-NOC-SOC/docs/RECOVERY.md)
- [Dashboard Evidence](AI-NOC-SOC/evidence/)
- [Project Completion Sheet (PDF)](AI-NOC-SOC/docs/AI-NOC-SOC-Phase-5.11-Completion.pdf)

| Project | Focus | Status |
| --- | --- | --- |
| [IAM Lab](IAM-Lab/) | Active Directory, RBAC, delegated administration, Group Policy, identity security assessment, and security auditing | Lab projects documented |
| [SOC Lab](SOC-Lab/) | Wazuh monitoring, Windows security events, file integrity monitoring, alert investigation, and incident response | Lab exercises documented |
| [Phishing Email Analyser](Phishing-Email-Analyser/) | Privacy-first, browser-based phishing detection with explainable risk scoring and security recommendations | Production v1.1 — educational use |
| [Network Traffic Triage Tool](Network-Traffic-Triage-Tool/) | Wireshark CSV analysis, network traffic statistics, and explainable rule-based security alerts | Phase 3 complete — 32/32 automated tests passed |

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

## Technical skills

Active Directory, RBAC, identity lifecycle management, PowerShell, Windows security auditing, VMware ESXi, OPNsense, WireGuard, Wazuh, incident response, phishing analysis, Wireshark CSV interpretation, network traffic triage, security alert investigation, HTML, CSS, and JavaScript.

## Career focus

IAM Analyst, Identity Security Analyst, SOC Analyst, Security Analyst, and Cybersecurity Operations roles.
