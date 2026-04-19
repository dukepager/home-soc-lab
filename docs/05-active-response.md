# 05 — Active Response (Automated Threat Blocking)

## SSH Brute Force Auto-Block

Automatically ban IPs that trigger the SSH brute force rule (5763) for 10 minutes.

### Configure on Wazuh Manager

```bash
docker exec -it single-node-wazuh.manager-1 bash
nano /var/ossec/etc/ossec.conf
```

Add inside the `<ossec_config>` block:

```xml
<active-response>
  <command>firewall-drop</command>
  <location>local</location>
  <rules_id>5763</rules_id>
  <timeout>600</timeout>
</active-response>
```

Restart the manager:
```bash
docker compose restart wazuh.manager
```

### Verify Active Response is Working

Watch the active response log:
```bash
docker exec single-node-wazuh.manager-1 \
  tail -f /var/ossec/logs/active-responses.log
```

## Manual Threat Response

### Find Attacking IPs in Splunk

```
index=wazuh sourcetype=wazuh_alerts rule.level>=10
| stats count by data.srcip rule.description
| sort -count
```

### Block IP via UFW

```bash
ufw deny from <attacker-ip> to any
ufw status numbered
```

### Unblock IP

```bash
ufw delete deny from <attacker-ip> to any
```

## Threat Intelligence Lookup

Check an IP against known threat databases:

- **AbuseIPDB:** https://www.abuseipdb.com
- **VirusTotal:** https://www.virustotal.com
- **Shodan:** https://www.shodan.io

### AbuseIPDB API Integration (Wazuh)

Add to `/var/ossec/etc/ossec.conf`:

```xml
<integration>
  <name>abuseipdb</name>
  <api_key>YOUR_ABUSEIPDB_API_KEY</api_key>
  <rule_id>5763,5712</rule_id>
  <alert_format>json</alert_format>
</integration>
```
