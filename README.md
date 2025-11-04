# Cribl Edge Grafana Dashboards

[![Grafana](https://img.shields.io/badge/Grafana-11.0%2B-orange?logo=grafana)](https://grafana.com/)
[![Cribl](https://img.shields.io/badge/Cribl-Edge-blue?logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMTYiIGhlaWdodD0iMTYiIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj48cmVjdCB3aWR0aD0iMTYiIGhlaWdodD0iMTYiIGZpbGw9IndoaXRlIi8+PC9zdmc+)](https://cribl.io/)
[![Prometheus](https://img.shields.io/badge/Prometheus-Compatible-green?logo=prometheus)](https://prometheus.io/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Production-ready Grafana dashboards for **Cribl Edge** monitoring, leveraging System Metrics (Host + Container) with comprehensive system resources, Docker container monitoring, and network security insights.

> **Built for [Cribl Edge System Metrics](https://docs.cribl.io/edge/sources-system-metrics/)** 

## 📊 Dashboard Suite

This repository contains **3 production-ready Grafana dashboards** designed for complete Cribl Edge infrastructure monitoring:

| Dashboard | Purpose | Panels | Size |
|-----------|---------|--------|------|
| **Fleet Overview** | Multi-node monitoring entry point | 6 | 25 KB |
| **Edge Complete** | Deep-dive single node analysis | 36 | 144 KB |
| **Security Audit** | Network security monitoring | 16 | 61 KB |

---

## 🗺️ 1. Fleet Overview Dashboard

**Purpose:** Multi-node fleet monitoring with color-coded health tiles and drill-down navigation.

![Fleet Overview Dashboard](images/dashboard-fleet-overview.png)

### Features
- ✅ Fleet-wide resource aggregations (CPU, Memory, Network)
- ✅ Per-node health tiles (green/yellow/red status indicators)
- ✅ Clickable drill-down to detailed node dashboard
- ✅ Docker container fleet status
- ✅ Network reliability indicators
- ✅ Supports multi-select node filtering

### Use Cases
- **Daily Monitoring**: First dashboard to check each morning
- **NOC/Wall Displays**: Perfect for operations centers
- **Fleet Health**: Quick assessment of all nodes at a glance
- **Navigation Hub**: Entry point to detailed dashboards

### Metrics
- `node_cpu_percent_active_all` - CPU usage aggregated
- `node_memory_Used_percent` - Memory usage aggregated
- `node_filesystem_used_percent` - Disk usage per node
- `docker_containers_*` - Container counts across fleet

---

## 🎯 2. Edge Complete Dashboard

**Purpose:** Comprehensive single-node monitoring covering system resources, Docker containers, network performance, and TCP/IP statistics.

![Edge Complete Dashboard](images/dashboard-edge-complete.png)

### Features

#### Section 1: Quick Stats
- System uptime, CPU cores, total memory, swap
- Circular gauges: CPU%, Load%, RAM%, Swap%
- Filesystem usage bars per mountpoint
- Container fleet status (running/stopped/paused/images)
- Process states breakdown
- Socket statistics (TCP/UDP/FDs)
- Node information table

#### Section 2: CPU Stats
- **Per-core CPU utilization** (multi-line timeseries)
- **CPU mode distribution** (user/system/iowait/etc stacked)
- **System load trends** (1/5/15 min averages)

#### Section 3: Network / Memory
- **Network traffic** (all interfaces, RX positive, TX negative)
- **Memory composition** (Active/Cached/Buffers/Free stacked)
- **Per-interface throughput** (filterable by interface)
- **Memory usage % trends** (Used/Available/Swap)

#### Section 4: Disks
- **Disk IO operations** (reads positive, writes negative)
- **Disk read/write rates** (stacked by device)
- **Filesystem usage trends** over time

#### Section 5: TCP/IP Statistics
- **TCP connection activity** (Active Opens, Passive Opens, Attempt Fails, Estab Resets)
- **TCP reliability issues** (Retransmissions, Errors, Timeouts, SYN retrans)
- **Network errors & drops** table (per interface)
- **TCP socket states** (Established, Time Wait, Close Wait, etc)

#### Section 6: Docker Engine
- **Container CPU usage** (stacked per container)
- **Memory page faults** (per container)
- **Network RX/TX** (stacked per container)

#### Section 7: Container Details
- **Comprehensive runtime table**: name, image, service, project, tasks, CPU total, uptime, network bytes, page faults
- Docker Compose metadata included

### Use Cases
- **Daily Troubleshooting**: Primary dashboard for performance investigation
- **Capacity Planning**: Historical trends for resource allocation
- **Incident Response**: Comprehensive view during outages
- **Performance Optimization**: Identify bottlenecks and resource contention

### Key Metrics (63 total)
- **CPU**: `node_cpu_seconds_total`, `node_cpu_percent_active_all`, `node_load*`
- **Memory**: `node_memory_*` (MemTotal, Used, Available, Active, Cached, Buffers, Swap)
- **Disk**: `node_disk_*`, `node_filesystem_*` (reads, writes, IOPS, usage)
- **Network**: `node_network_*` (receive/transmit bytes/errors/drops)
- **TCP/IP**: `node_netstat_Tcp_*`, `node_socket_*` (connections, states, errors)
- **Docker**: `docker_containers_*`, `container_cpu_*`, `container_memory_*`, `container_network_*`
- **System**: `node_uptime_seconds`, `node_processes_*`, `node_open_fds`

---

## 🔒 3. Security Audit Dashboard

**Purpose:** Network security monitoring and audit posture using low-level kernel metrics to detect threats, anomalies, and misconfigurations.

![Security Audit Dashboard](images/dashboard-security-audit.png)

### Features

#### Section 1: Security Posture Overview (8 stat cards)
- **Zombie Processes** - Malware/crash indicator
- **Blocked Processes** - Resource contention
- **TCP Listeners** - Backdoor detection
- **TCP Established** - Connection monitoring
- **Open FDs** - Resource exhaustion indicator
- **UDP Sockets** - Flood attack indicator
- **TCP Time Wait** - Connection churn
- **Net RX Errors** - Hardware/malformed packets

#### Section 2: TCP Connection Monitoring
- **TCP Connection Activity** - Active Opens (outbound), Passive Opens (inbound), Attempt Fails (scan detection), Estab Resets (forced close)
- **TCP Socket States** - Stacked area showing all connection states over time

#### Section 3: Network Security Events (Last 5 Minutes)
- **ICMP Events** - Destination Unreachable, Redirects (MITM detection)
- **IP Layer Errors** - Header errors, Unknown protocols, Address errors (spoofing detection)
- **TCP Reliability Issues** - Retransmissions, Input Errors, Timeouts
- **Network Errors & Drops** - RX/TX errors and drops per interface

#### Section 4: Historical Trends (7 Days)
- **UDP Activity** - Socket usage, memory consumption
- **File Descriptor Usage** - Trend toward resource exhaustion

### Threat Detection

| Threat Type | Detection Method | Indicators |
|-------------|------------------|------------|
| **Port Scanning** | TCP Attempt Fails spike | Sudden increase from 2/min → 500/min |
| **DDoS Attack** | TCP/UDP socket surge | Passive Opens: 10,000/sec, UDP sockets: 50,000 |
| **Data Exfiltration** | Active Opens at odd hours | Spike at 3 AM to unknown external IP |
| **MITM Attack** | ICMP Redirects | InRedirects > 0 from unexpected source |
| **Malware Activity** | Zombie processes | Zombie count > 0, new TCP listeners |
| **Resource Exhaustion** | FD/Socket limits | Open FDs approaching system limit |

### Use Cases
- **Weekly Security Reviews**: Check for non-zero ICMP/IP/TCP events
- **Incident Investigation**: Correlate network anomalies with attacks
- **Compliance Audits**: Track security posture over time
- **Baseline Establishment**: 2-4 weeks to understand normal patterns
- **Anomaly Detection**: Visual alerts when metrics deviate from baseline

### Key Metrics (30+ security-focused)
- **Process Health**: `node_processes_state`, `node_procs_blocked`, `node_open_fds`
- **Network Access**: `node_netstat_Tcp_*` (ActiveOpens, PassiveOpens, AttemptFails, EstabResets)
- **ICMP Activity**: `node_netstat_Icmp_*` (InDestUnreachs, InRedirects, OutRedirects)
- **UDP Traffic**: `node_sockstat_UDP_inuse`, `node_sockstat_UDP_mem_bytes`, `node_socket_udp_total`
- **IP Errors**: `node_netstat_Ip_*` (InHdrErrors, InUnknownProtos, InAddrErrors, OutDiscards)
- **TCP States**: `node_socket_tcp_*` (established, listen, time_wait, close_wait, syn_recv)

---

## 🚀 Quick Start

### Prerequisites

- **[Cribl Edge](https://cribl.io/edge/)**: With System Metrics source configured
  - **Host Metrics**: Set to `All` ✅ — [Documentation](https://docs.cribl.io/edge/sources-system-metrics/#host-metrics)
  - **Container Metrics**: Set to `All` ✅ — [Documentation](https://docs.cribl.io/edge/sources-system-metrics/#container-metrics)
  - **Pipeline**: Passthru to Prometheus destination — [Pipeline Guide](https://docs.cribl.io/edge/pipelines/)
- **Prometheus**: Compatible datasource receiving metrics from Cribl Edge
  - Cribl Edge sends metrics via [Remote Write](https://docs.cribl.io/edge/destinations-prometheus/)
- **Grafana**: Version 11.0+ (or Grafana Cloud)
  - Grafana 10.3-10.9: Partial support, may need conversion
  - Grafana 10.2 or earlier: Requires conversion to standard JSON


> 
> **📚 Official Cribl Docs:** [System Metrics Source](https://docs.cribl.io/edge/sources-system-metrics/) | [Prometheus Destination](https://docs.cribl.io/edge/destinations-prometheus/)

### Installation

1. **Clone this repository**
   ```bash
   git clone <repository-url>
   cd cribl-edge-grafana-dashboards
   ```

2. **Import dashboards into Grafana**
   
   **Option A: Via UI (Grafana 11.0+)**
   - Navigate to **Dashboards** → **Import**
   - Upload the JSON file or paste the JSON content
   - Select your Prometheus datasource
   - Click **Import**

   **Option B: Via API**
   ```bash
   # Set your Grafana credentials
   GRAFANA_URL="http://your-grafana:3000"
   API_KEY="your-api-key"

   # Import Fleet Overview
   curl -X POST "$GRAFANA_URL/api/dashboards/db" \
     -H "Authorization: Bearer $API_KEY" \
     -H "Content-Type: application/json" \
     -d @cribl-fleet-overview.json

   # Import Edge Complete
   curl -X POST "$GRAFANA_URL/api/dashboards/db" \
     -H "Authorization: Bearer $API_KEY" \
     -H "Content-Type: application/json" \
     -d @cribl-edge-complete.json

   # Import Security Audit
   curl -X POST "$GRAFANA_URL/api/dashboards/db" \
     -H "Authorization: Bearer $API_KEY" \
     -H "Content-Type: application/json" \
     -d @cribl-security-audit.json
   ```

3. **Configure datasource**
   - Each dashboard uses the `${PROM_DS}` template variable
   - Select your Prometheus datasource during import
   - Or update the datasource in Dashboard Settings after import

4. **Set homepage** (recommended)
   - Go to **Configuration** → **Preferences** → **Home Dashboard**
   - Select **"Cribl Edge - Fleet Overview"**

### Dashboard Variables

All dashboards support template variables for flexibility:

| Variable | Dashboard | Purpose | Type |
|----------|-----------|---------|------|
| `$node` | Fleet Overview, Edge Complete | Node selector | Query (label_values) |
| `$host` | Security Audit | Host selector | Query (label_values) |
| `$disk` | Edge Complete | Disk device filter | Query (multi-select) |
| `$iface` | Edge Complete | Network interface filter | Query (multi-select) |

---

## 📋 Required Metrics

### Cribl Edge System Metrics

These dashboards are designed exclusively for **[Cribl Edge System Metrics](https://docs.cribl.io/edge/sources-system-metrics/)** with:
- **Host Metrics**: `All` ✅
- **Container Metrics**: `All` ✅

Cribl Edge's System Metrics source collects comprehensive system and container metrics in Prometheus-compatible format, eliminating the need for separate node_exporter or cAdvisor deployments.

**System Metrics:**
- `node_uptime_seconds`, `node_cpu_*`, `node_memory_*`, `node_load*`

**Disk Metrics:**
- `node_disk_*`, `node_filesystem_*`

**Network Metrics:**
- `node_network_*`, `node_socket_*`, `node_sockstat_*`, `node_netstat_*`

**Process Metrics:**
- `node_processes_*`, `node_procs_*`, `node_open_fds`

**System Info:**
- `node_uname_info`, `node_boot_time_seconds`

### Docker/cAdvisor Metrics

**Container Metrics:**
- `container_cpu_usage_seconds_total`
- `container_memory_pgfault`
- `container_network_receive_bytes_total`, `container_network_transmit_bytes_total`
- `container_tasks`
- `container_start_time_seconds`

**Docker Engine Metrics:**
- `docker_containers`, `docker_containers_running`, `docker_containers_stopped`, `docker_containers_paused`
- `docker_images`
- `docker_server_version`

## 🎨 Dashboard Usage Patterns

### Daily Workflow (2 minutes)
1. Open **Fleet Overview**
2. Check node health tiles (all green?)
3. If yellow/red → Click tile → Drill to **Edge Complete**
4. Investigate specific section (CPU, Memory, Network, etc.)

### Weekly Security Review (10 minutes)
1. Open **Security Audit**
2. Check Security Posture Overview (top row stats)
3. Review ICMP/IP/TCP Events bar gauges (all zeros = good)
4. Note any unusual FD/UDP/TCP trends in Historical section
5. If anomalies found → Correlate with **Edge Complete** dashboard

### Incident Response
1. **Alert received** → Open **Fleet Overview** to identify affected node(s)
2. **Drill down** → Click node tile → **Edge Complete** dashboard
3. **Identify section** → Navigate to relevant section (CPU spike? Memory leak? Network issue?)
4. **Security check** → Switch to **Security Audit** to rule out attacks
5. **Correlate** → Compare timelines across dashboards

### Capacity Planning (Monthly)
1. Open **Edge Complete** dashboard
2. Set time range to **Last 30 days**
3. Review trends in:
   - CPU usage (approaching limits?)
   - Memory usage (growth pattern?)
   - Disk usage (exhaustion forecast?)
   - Network throughput (bandwidth limits?)
4. Document findings for resource allocation decisions

---

## 🔧 Customization

### Label Support

The dashboards support both `host` and `cribl_host` labels:

**Fleet Overview & Edge Complete:**
- Use `$node` variable
- Query: `label_values(node_uname_info, host)`
- Works with both label types

**Security Audit:**
- Use `$host` variable
- Query: `label_values(node_netstat_Tcp_ActiveOpens, host)`
- To standardize: Change `$host` → `$node` in dashboard JSON

### Thresholds

All stat panels and gauges use color thresholds. Adjust based on your SLAs:

**Example: CPU Usage Gauge**
```json
"thresholds": {
  "mode": "absolute",
  "steps": [
    { "color": "green", "value": null },
    { "color": "yellow", "value": 60 },
    { "color": "orange", "value": 75 },
    { "color": "red", "value": 90 }
  ]
}
```

### Refresh Rates

Default refresh intervals:
- **Fleet Overview**: 30s
- **Edge Complete**: 30s
- **Security Audit**: 1m

Adjust based on your monitoring needs and Prometheus load.

---

## 📊 Metrics Coverage

This dashboard suite uses **63 unique metrics** from an available pool of **485+ metrics** collected by node_exporter and cAdvisor. This 13% utilization is **intentional** - we focus on high-value, actionable metrics rather than exhaustive coverage.

### Metric Categories

| Category | Metrics Used | Coverage | Purpose |
|----------|--------------|----------|---------|
| **CPU** | 3/9 | 33% | Core utilization, load, and per-core breakdown |
| **Memory** | 9/19 | 47% | Composition, usage %, swap, buffers, cache |
| **Disk** | 5/42 | 12% | IO operations, throughput, filesystem usage |
| **Network** | 14/29 | 48% | Traffic, errors, drops, per-interface stats |
| **Netstat** | 8/300 | 3% | TCP connection tracking, ICMP, IP errors |
| **Container** | 8/25 | 32% | CPU, memory, network, task count, uptime |
| **Docker** | 5/6 | 83% | Container counts, image counts, version |
| **System** | 11/28 | 39% | Uptime, processes, FDs, sockets, load |

---

## 🏗️ Architecture

### Dashboard Format

These dashboards use **Grafana v2beta1 API format** (Kubernetes-style), which is:
- ✅ Native to Grafana 11.0+ and Grafana Cloud
- ✅ More structured and maintainable than legacy format
- ✅ Better support for programmatic dashboard management
- ✅ Forward-compatible with future Grafana versions

### Design Philosophy

1. **High Signal-to-Noise Ratio**: Only actionable metrics, no vanity metrics
2. **Visual Hierarchy**: Most important metrics at the top, details below
3. **No Duplicate Data**: Fixed all table panel issues with instant queries and groupBy transformations
4. **Color-Coded Alerts**: Green = good, Yellow = monitor, Orange = investigate, Red = critical
5. **Drill-Down Navigation**: Fleet → Node → Section for efficient troubleshooting

---

## 🤝 Contributing

Contributions are welcome! Please follow these guidelines:

1. **Fork the repository**
2. **Create a feature branch** (`git checkout -b feature/new-panel`)
3. **Test your changes** with live Prometheus data
4. **Ensure no duplicate rows** in table panels (use instant queries + groupBy)
5. **Update README** if adding new panels or metrics
6. **Submit a pull request**

### Development Tips

- Use **Grafana 11.0+** for development (native v2beta1 support)
- Test with real Cribl Edge nodes, not mock data
- Verify all queries use correct label selectors (`host=~"$node"`)
- Check panel descriptions for clarity
- Ensure thresholds match operational SLAs

---

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- **Grafana Labs** for the amazing visualization platform
- **Prometheus** for the robust monitoring ecosystem
- **Cribl** for the edge node software
- Community feedback that shaped these dashboards

---

## 📞 Support

- **Issues**: Please open an issue in this repository
- **Cribl Edge Docs**: [System Metrics](https://docs.cribl.io/edge/sources-system-metrics/) | [Prometheus Destination](https://docs.cribl.io/edge/destinations-prometheus/) | [Pipelines](https://docs.cribl.io/edge/pipelines/)
- **Cribl Community**: Join [Cribl Community Slack](https://cribl.io/community/)
- **Grafana Docs**: [Dashboard Documentation](https://grafana.com/docs/) | [Prometheus Integration](https://grafana.com/docs/grafana/latest/datasources/prometheus/)
- **Community**: [Grafana Community](https://community.grafana.com/) | [r/cribl](https://reddit.com/r/cribl)

---

**Made with ❤️ for the Cribl and observability community**

