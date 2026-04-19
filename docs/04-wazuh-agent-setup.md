# 04 — Wazuh Agent Setup

## macOS Agent

### Download

```bash
# Apple Silicon (M1/M2/M3)
curl -so wazuh-agent.pkg https://packages.wazuh.com/4.x/macos/wazuh-agent-4.7.2-1.arm64.pkg

# Intel Mac
curl -so wazuh-agent.pkg https://packages.wazuh.com/4.x/macos/wazuh-agent-4.7.2-1.x86_64.pkg
```

Check architecture:
```bash
uname -m
# arm64 = Apple Silicon
# x86_64 = Intel
```

### Install

```bash
sudo installer -pkg ~/wazuh-agent.pkg -target /
```

### Configure Manager Address

```bash
sudo sed -i '' 's/MANAGER_IP/<your-vps-ip>/' /Library/Ossec/etc/ossec.conf

# Verify
sudo grep -A2 "<address>" /Library/Ossec/etc/ossec.conf
```

### Start Agent

```bash
sudo /Library/Ossec/bin/wazuh-control start
sudo /Library/Ossec/bin/wazuh-control status
```

### Verify Connection on Manager (VPS)

```bash
docker exec single-node-wazuh.manager-1 /var/ossec/bin/agent_control -l
```

Expected output:
```
ID: 001, Name: your-hostname, IP: any, Active
```

## Linux Agent

```bash
# Add Wazuh repo
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | apt-key add -
echo "deb https://packages.wazuh.com/4.x/apt/ stable main" \
  | tee /etc/apt/sources.list.d/wazuh.list

apt update
WAZUH_MANAGER="<your-vps-ip>" apt install wazuh-agent -y
systemctl enable wazuh-agent
systemctl start wazuh-agent
```

## Windows Agent

Download from: https://packages.wazuh.com/4.x/windows/wazuh-agent-4.7.2-1.msi

Install via PowerShell:
```powershell
.\wazuh-agent-4.7.2-1.msi /q WAZUH_MANAGER="<your-vps-ip>"
NET START WazuhSvc
```
