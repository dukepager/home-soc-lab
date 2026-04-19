# 01 — VPS & Firewall Setup

## VPS Requirements

- Ubuntu/Debian VPS (minimum 2GB RAM recommended)
- Root or sudo access
- Public IP address

## UFW Configuration

```bash
ufw allow 22/tcp      # SSH
ufw allow 443/tcp     # Wazuh Dashboard
ufw allow 1514/tcp    # Wazuh Agent communication
ufw allow 1515/tcp    # Wazuh Agent enrollment
ufw allow 8000/tcp    # Splunk Web UI
ufw enable
ufw status
```

## Cloud Firewall (Hostinger / Provider Panel)

Add inbound rules for:

| Port | Protocol | Source | Purpose |
|------|----------|--------|---------|
| 22 | TCP | Your IP | SSH |
| 443 | TCP | 0.0.0.0/0 | Wazuh Dashboard |
| 1514 | TCP | 0.0.0.0/0 | Wazuh Agents |
| 1515 | TCP | 0.0.0.0/0 | Agent Enrollment |
| 8000 | TCP | Your IP | Splunk |

## Install Docker

```bash
apt update && apt upgrade -y
apt install -y docker.io docker-compose-v2
systemctl enable docker
systemctl start docker
```
