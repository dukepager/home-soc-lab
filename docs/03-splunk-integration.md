# 03 — Splunk Integration

## Find the Wazuh alerts.json Host Path

```bash
docker inspect single-node-wazuh.manager-1 | grep -A3 "wazuh_logs"
```

The host path will be:
```
/var/lib/docker/volumes/single-node_wazuh_logs/_data/alerts/alerts.json
```

## Fix Permissions

Splunk runs as a different user than the Wazuh container. Fix read permissions:

```bash
chmod o+x /var/lib/docker/volumes/single-node_wazuh_logs/_data/
chmod o+x /var/lib/docker/volumes/single-node_wazuh_logs/_data/alerts/
chmod o+r /var/lib/docker/volumes/single-node_wazuh_logs/_data/alerts/alerts.json
```

## Add Splunk Monitor Input

```bash
ALERTS="/var/lib/docker/volumes/single-node_wazuh_logs/_data/alerts/alerts.json"
/opt/splunk/bin/splunk add monitor "$ALERTS" \
  -index wazuh \
  -sourcetype wazuh_alerts \
  -auth 'admin:yourpassword' \
  --run-as-root
```

## Configure Custom Sourcetype

Add to `/opt/splunk/etc/system/local/props.conf`:

```ini
[wazuh_alerts]
KV_MODE = json
NO_BINARY_CHECK = true
category = Application
description = Wazuh IDS Alerts
TIME_PREFIX = \"timestamp\":\"
TIME_FORMAT = %Y-%m-%dT%H:%M:%S.%3N%z
MAX_TIMESTAMP_LOOKAHEAD = 32
```

Restart Splunk:
```bash
/opt/splunk/bin/splunk restart --run-as-root
```

## Verify in Splunk Search

```
index=wazuh sourcetype=wazuh_alerts | head 20
```

## Create High-Severity Alert

Search:
```
index=wazuh sourcetype=wazuh_alerts rule.level>=10
| table _time agent.name rule.level rule.description full_log
```

Save As → Alert:
- Type: Real-time
- Trigger: Per-Result
- Action: Add to Triggered Alerts

## Build SOC Dashboard

**Panel 1 — Alert Timeline:**
```
index=wazuh sourcetype=wazuh_alerts | timechart count by rule.level
```

**Panel 2 — Top Alerts by Agent:**
```
index=wazuh sourcetype=wazuh_alerts
| stats count by agent.name rule.description rule.level
| sort -rule.level
```

**Panel 3 — Top 10 Alert Types:**
```
index=wazuh sourcetype=wazuh_alerts
| stats count by rule.description
| sort -count
| head 10
```
