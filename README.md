# Home SOC Lab

A fully operational Security Operations Center (SOC) built on a cloud VPS using enterprise-grade open-source tools. This project mirrors real-world SOC architecture used by security teams to monitor, detect, and respond to threats.

---

## Architecture

```
Monitored Endpoints (Agents)
        |
        | Wazuh Agent (encrypted, port 1514)
        v
┌─────────────────────────────────────┐
│         Hostinger VPS (Ubuntu)      │
│                                     │
│  ┌──────────────────────────────┐   │
│  │     Docker: Wazuh Stack      │   │
│  │  ┌──────────────────────┐    │   │
│  │  │   Wazuh Manager      │    │   │
│  │  │   (Detection Engine) │    │   │
│  │  └──────────┬───────────┘    │   │
│  │             │ alerts.json    │   │
│  │  ┌──────────▼───────────┐    │   │
│  │  │   Wazuh Indexer      │    │   │
│  │  │   (OpenSearch)       │    │   │
│  │  └──────────────────────┘    │   │
│  │  ┌──────────────────────┐    │   │
│  │  │   Wazuh Dashboard    │    │   │
│  │  │   (port 443)         │    │   │
│  │  └──────────────────────┘    │   │
│  └──────────────────────────────┘   │
│                                     │
│  ┌──────────────────────────────┐   │
│  │   Splunk Enterprise          │   │
│  │   (SIEM — port 8000)         │   │
│  │   • Ingests alerts.json      │   │
│  │   • Real-time alerting       │   │
│  │   • SOC Dashboard            │   │
│  └──────────────────────────────┘   │
└─────────────────────────────────────┘
```

---

## Stack

| Tool | Version | Role |
|------|---------|------|
| Wazuh Manager | 4.7.2 | HIDS — log analysis, rule-based detection |
| Wazuh Indexer | 4.7.2 | OpenSearch — event storage and search |
| Wazuh Dashboard | 4.7.2 | Security event visualization |
| Splunk Enterprise | Latest | SIEM — ingestion, alerting, dashboards |
| Docker Compose | Single-node | Container orchestration |
| UFW + Cloud Firewall | - | Network perimeter control |

---

## What It Detects

- SSH brute force and login anomalies
- File integrity changes (rootkits, malware persistence)
- New open ports and unauthorized services
- Privilege escalation attempts
- Policy violations and compliance failures
- Network port scanning

---

## Features Built

- **Wazuh single-node stack** deployed via Docker Compose with custom SSL certificates
- **Splunk SIEM integration** — live ingestion of `alerts.json` via file monitor
- **Custom sourcetype** (`wazuh_alerts`) with JSON parsing and timestamp extraction
- **Real-time Splunk alert** — triggers on `rule.level >= 10` (high severity)
- **SOC Dashboard** with 3 panels:
  - Alerts by Severity Over Time (line chart)
  - Top Alerts by Agent (statistics table)
  - Top 10 Alert Types (pie chart)
- **Wazuh agent** deployed on macOS endpoint, reporting to manager
- **Active response** configuration for automated threat blocking

---

## Setup

See the full setup guides in [`docs/`](docs/):

- [01 - VPS & Firewall Setup](docs/01-vps-firewall-setup.md)
- [02 - Wazuh Docker Deployment](docs/02-wazuh-docker-deployment.md)
- [03 - Splunk Integration](docs/03-splunk-integration.md)
- [04 - Wazuh Agent Setup](docs/04-wazuh-agent-setup.md)
- [05 - Active Response](docs/05-active-response.md)

---

## Key Splunk Searches

**All high-severity alerts:**
```
index=wazuh sourcetype=wazuh_alerts rule.level>=10
| table _time agent.name rule.level rule.description
```

**Top attacking IPs:**
```
index=wazuh sourcetype=wazuh_alerts rule.level>=10
| stats count by data.srcip rule.description
| sort -count
```

**Alert timeline:**
```
index=wazuh sourcetype=wazuh_alerts
| timechart count by rule.level
```

---

## Skills Demonstrated

- Linux server administration (Ubuntu/Debian)
- Docker and Docker Compose deployment
- Network security (firewall configuration, port management)
- SIEM deployment and configuration (Splunk Enterprise)
- HIDS deployment (Wazuh)
- Log ingestion and parsing pipeline
- Security alerting and dashboard creation
- Endpoint monitoring (macOS agent deployment)
- SSL/TLS certificate management

---

## Next Steps

- [ ] SSH brute force auto-block via Wazuh active response
- [ ] AbuseIPDB / VirusTotal threat intelligence integration
- [ ] GeoIP mapping of attack sources
- [ ] Additional agents (Windows, Linux)
- [ ] Honeypot deployment
- [ ] Compliance reporting (PCI-DSS / CIS benchmarks)

---

## References

- [Wazuh Documentation](https://documentation.wazuh.com)
- [Wazuh Docker Repository](https://github.com/wazuh/wazuh-docker)
- [Splunk Documentation](https://docs.splunk.com)
