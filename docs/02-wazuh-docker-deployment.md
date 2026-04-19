# 02 — Wazuh Docker Deployment

## Clone the Repository

```bash
cd ~
git clone https://github.com/wazuh/wazuh-docker.git --branch v4.7.2
cd wazuh-docker/single-node
```

## Generate SSL Certificates

```bash
# Clean any broken mounts first
rm -rf config/wazuh_indexer_ssl_certs config/wazuh_dashboard_ssl_certs
mkdir -p config/wazuh_indexer_ssl_certs config/wazuh_dashboard_ssl_certs

# Generate certs
docker compose -f generate-indexer-certs.yml run --rm generator

# Verify files were created
ls -la config/wazuh_indexer_ssl_certs/
```

Expected output — you should see `.pem` files, not empty directories:
```
-r-------- root-ca.pem
-r-------- wazuh.indexer.pem
-r-------- wazuh.indexer-key.pem
-r-------- wazuh.dashboard.pem
...
```

## RAM Optimization (low-resource VPS)

Edit `docker-compose.yml` to add memory limits:

```yaml
services:
  wazuh.manager:
    deploy:
      resources:
        limits:
          memory: 512m

  wazuh.indexer:
    environment:
      - OPENSEARCH_JAVA_OPTS=-Xms512m -Xmx512m
    deploy:
      resources:
        limits:
          memory: 1g

  wazuh.dashboard:
    deploy:
      resources:
        limits:
          memory: 256m
```

## Start the Stack

```bash
docker compose up -d
docker compose ps
docker stats --no-stream
```

## Default Credentials

- **URL:** `https://<your-vps-ip>`
- **Username:** `admin`
- **Password:** `SecretPassword`

> Change the default password after first login.
