# HPE Alletra MP B10000 — Prometheus Exporter

A production-grade Prometheus exporter that collects **health**, **performance**, **capacity**, **hardware**, and **replication** metrics from the HPE Alletra MP B10000 all-NVMe storage system via the HPE REST API (WSAPI / Primera-compatible endpoint).

---

## 📐 Architecture

```
HPE Alletra MP B10000
   HTTPS REST API (port 443)
         │
         ▼
  ┌─────────────────────┐
  │  alletra-exporter   │  :9741/metrics   ◄─── Prometheus scrapes every 30s
  │  (Python container) │
  └─────────────────────┘
         │
         ▼
  ┌─────────────┐      ┌─────────────┐
  │  Prometheus │─────►│   Grafana   │  :3000
  │    :9090    │      └─────────────┘
  └──────┬──────┘
         │
  ┌──────▼──────────┐
  │  Alertmanager   │  :9093
  │  (email/PD/     │
  │   Slack)        │
  └─────────────────┘
```

---

## 📊 Metrics Collected

### System Health
| Metric | Description |
|--------|-------------|
| `hpe_alletra_b10000_system_health` | Overall system health (1=ok, 2=degraded, 3=failed) |
| `hpe_alletra_b10000_system_uptime_seconds` | System uptime |
| `hpe_alletra_b10000_system_online_nodes` | Online controller count |
| `hpe_alletra_b10000_alerts_total` | Active alerts by severity |

### Node / Controller
| Metric | Description |
|--------|-------------|
| `hpe_alletra_b10000_node_health` | Node health per controller |
| `hpe_alletra_b10000_node_temperature_celsius` | Per-sensor temperatures |
| `hpe_alletra_b10000_node_cpu_utilization_percent` | CPU utilisation |
| `hpe_alletra_b10000_node_memory_bytes` | Installed DRAM |
| `hpe_alletra_b10000_node_cache_bytes` | NVDIMM cache capacity |

### Drives
| Metric | Description |
|--------|-------------|
| `hpe_alletra_b10000_drive_health` | Drive health (labeled by position) |
| `hpe_alletra_b10000_drive_life_remaining_percent` | SSD/NVMe endurance remaining |
| `hpe_alletra_b10000_drive_temperature_celsius` | Drive temperature |
| `hpe_alletra_b10000_drive_capacity_bytes` | Raw drive capacity |
| `hpe_alletra_b10000_drive_wear_indicator` | NVMe wear level indicator |

### PSU / Fan / Battery
| Metric | Description |
|--------|-------------|
| `hpe_alletra_b10000_psu_health` | Power supply health |
| `hpe_alletra_b10000_psu_power_watts` | PSU output power |
| `hpe_alletra_b10000_fan_health` | Fan health status |
| `hpe_alletra_b10000_fan_speed_rpm` | Fan RPM |
| `hpe_alletra_b10000_battery_health` | Battery/NVDIMM backup health |
| `hpe_alletra_b10000_battery_charge_percent` | Battery charge level |

### Performance
| Metric | Description |
|--------|-------------|
| `hpe_alletra_b10000_system_read_iops` | System-wide read IOPS |
| `hpe_alletra_b10000_system_write_iops` | System-wide write IOPS |
| `hpe_alletra_b10000_system_read_throughput_bytes` | Read throughput bytes/sec |
| `hpe_alletra_b10000_system_write_throughput_bytes` | Write throughput bytes/sec |
| `hpe_alletra_b10000_system_read_latency_microseconds` | Average read latency (µs) |
| `hpe_alletra_b10000_system_write_latency_microseconds` | Average write latency (µs) |
| `hpe_alletra_b10000_system_cache_hit_read_percent` | Cache read hit % |
| `hpe_alletra_b10000_system_busy_percent` | System busy % |
| `hpe_alletra_b10000_volume_read_iops` | Per-volume read IOPS |
| `hpe_alletra_b10000_port_read_iops` | Per-port read IOPS |
| `hpe_alletra_b10000_drive_read_iops` | Per-drive read IOPS |

### Capacity
| Metric | Description |
|--------|-------------|
| `hpe_alletra_b10000_system_total_capacity_bytes` | Raw total system capacity |
| `hpe_alletra_b10000_system_free_capacity_bytes` | Free system capacity |
| `hpe_alletra_b10000_system_capacity_utilization_ratio` | Overall utilisation (0–1) |
| `hpe_alletra_b10000_pool_total_bytes` | Per-pool usable capacity |
| `hpe_alletra_b10000_pool_used_bytes` | Per-pool used capacity |
| `hpe_alletra_b10000_pool_utilization_ratio` | Per-pool utilisation (0–1) |
| `hpe_alletra_b10000_pool_dedup_compression_ratio` | Dedup+compression savings |
| `hpe_alletra_b10000_volume_virtual_size_bytes` | Volume provisioned size |
| `hpe_alletra_b10000_volume_used_bytes` | Volume actual used |
| `hpe_alletra_b10000_volume_thin_savings_ratio` | Thin provisioning savings |

### Replication
| Metric | Description |
|--------|-------------|
| `hpe_alletra_b10000_rcg_status` | Remote Copy Group status |
| `hpe_alletra_b10000_rcg_replication_lag_seconds` | Replication lag |
| `hpe_alletra_b10000_rcg_sync_progress_percent` | Sync progress % |
| `hpe_alletra_b10000_rclink_status` | Remote Copy link status |
| `hpe_alletra_b10000_rclink_latency_microseconds` | Link RTT |

---

## 🚀 Deployment

### Prerequisites
- Docker 24+ and Docker Compose v2
- Network access from the exporter host to the HPE Alletra MP B10000 management IP (port 443)
- A **read-only** HPE user account (Super, Browse, or custom role with Monitor permission)

### Step 1 – Clone / copy the project

```bash
git clone https://github.com/your-org/hpe-alletra-exporter.git
cd hpe-alletra-exporter/docker
```

### Step 2 – Configure credentials

```bash
cp ../.env.example .env
nano .env   # fill in ALLETRA_HOST, ALLETRA_USERNAME, ALLETRA_PASSWORD
```

### Step 3 – Build and start the stack

```bash
docker compose up -d --build
```

### Step 4 – Verify the exporter

```bash
# Check raw metrics
curl http://localhost:9741/metrics | grep hpe_alletra

# Check a specific metric
curl -s http://localhost:9741/metrics | grep system_health
```

### Step 5 – Open Grafana

1. Navigate to `http://localhost:3000`
2. Login with `admin` / `admin` (change immediately!)
3. Go to **Dashboards → HPE Alletra MP B10000 → Overview**

---

## 🏗️ Running Without Docker (Development)

```bash
# Install dependencies
pip install -r requirements.txt

# Set environment variables
export ALLETRA_HOST=192.168.1.100
export ALLETRA_USERNAME=3parcli
export ALLETRA_PASSWORD=mysecretpassword

# Run the exporter
python exporter.py --port 9741

# Optional flags
python exporter.py \
  --host 192.168.1.100 \
  --username 3parcli \
  --password mysecretpassword \
  --port 9741 \
  --scrape-interval 30 \
  --log-level DEBUG \
  --disable-tls-verify       # only for lab / self-signed cert environments
```

---

## 🔐 HPE API User Setup

Create a dedicated read-only user on the HPE Alletra / Primera management console:

```bash
# Via SSH to the Alletra CLI
createuser -p <password> -u oper prometheus_exporter
```

Or via the SSMC / HPE Alletra Management Console:
- Users & Roles → New User
- Role: **Browse** (read-only)
- Username: `prometheus_exporter`

---

## 🔔 Alert Rules Summary

| Alert | Severity | Threshold |
|-------|----------|-----------|
| AlletraSystemDegraded | Critical | system_health > 1 for 2m |
| AlletraNodeDown | Critical | node_health >= 3 for 1m |
| AlletraDriveFailed | Critical | drive_health >= 3 immediately |
| AlletraDriveLowLife | Warning | SSD life < 15% for 10m |
| AlletraHighTemperature | Warning | node temp > 70°C for 5m |
| AlletraCriticalTemperature | Critical | node temp > 80°C for 2m |
| AlletraPoolHighUtilization | Warning | pool utilisation > 80% for 15m |
| AlletraPoolCriticalUtilization | Critical | pool utilisation > 90% for 5m |
| AlletraHighReadLatency | Warning | read latency > 5ms for 10m |
| AlletraRCGStopped | Critical | RCG status = stopped for 2m |
| AlletraRCLinkDown | Critical | RC link down for 1m |

---

## 📁 Project Structure

```
hpe-alletra-exporter/
├── exporter.py                     # Main entry point
├── requirements.txt
├── .env.example
├── config/
│   ├── __init__.py
│   └── settings.py                 # Configuration dataclass & constants
├── utils/
│   ├── __init__.py
│   └── alletra_client.py           # REST API client (auth, retry, all endpoints)
├── collectors/
│   ├── __init__.py
│   ├── health_collector.py         # System, node, drive, PSU, fan, battery health
│   ├── performance_collector.py    # IOPS, throughput, latency, queue depth
│   ├── capacity_collector.py       # Pools, volumes, system capacity
│   ├── hardware_collector.py       # Inventory, thermal, power summary
│   └── replication_collector.py    # Remote Copy Groups & links
└── docker/
    ├── Dockerfile
    ├── docker-compose.yml
    ├── prometheus.yml
    ├── alert_rules.yml
    ├── alertmanager.yml
    └── grafana/
        └── provisioning/
            ├── datasources/
            │   └── prometheus.yml
            └── dashboards/
                ├── dashboards.yml
                └── alletra_overview.json  # Auto-provisioned Grafana dashboard
```

---

## 🐛 Troubleshooting

| Problem | Solution |
|---------|----------|
| `Authentication failed: HTTP 403` | Check username/password and user role (needs Browse/Monitor) |
| `SSL: CERTIFICATE_VERIFY_FAILED` | Add `--disable-tls-verify` or import the Alletra CA cert |
| All metrics show 0 | Enable DEBUG logging: `LOG_LEVEL=DEBUG` and check API responses |
| Grafana shows "No data" | Verify Prometheus target is UP at `http://localhost:9090/targets` |
| `Connection refused` to port 443 | Confirm Alletra WSAPI service is enabled: `showwsapi` on CLI |

### Enable WSAPI on HPE Alletra / Primera (if disabled)
```bash
# SSH to the array and run:
startwsapi
setwsapi -pol no_tls_strict   # optional: relax TLS for internal networks
showwsapi                      # verify status = 'Enabled'
```

---

## 📝 License

MIT License. See LICENSE file for details.

