# Homelab Monitoring Runbook (Prometheus, Grafana, NetFlow)

Dec 6, 2026 · @Lyra

## Overview

One small LXC on pve02 collects two kinds of data from all three Proxmox nodes and shows both in Grafana. **Resource metrics** (CPU, RAM, disk, per-VM bandwidth) come from the Proxmox API and node\_exporter into Prometheus. **Traffic flows** (source and destination IP, port, protocol, bytes) come from softflowd on each node's `vmbr0` into ClickHouse.

&#91;embedded content: monitoring architecture · 3 nodes → 1 LXC → Grafana\]

### What each piece does

| Piece | Runs on | Job |
| --- | --- | --- |
| pve-exporter | Monitoring LXC | Reads the Proxmox API: CPU, RAM, disk I/O, network in/out and up/down for every node, VM and LXC |
| node\_exporter | Each Proxmox node | Host detail the API lacks: per-filesystem usage, temperatures, load |
| Prometheus | Monitoring LXC | Collects metrics every 30 s, keeps 90 days, evaluates alert rules |
| softflowd | Each Proxmox node | Watches `vmbr0`, summarises every connection into a NetFlow record, sends it to the LXC |
| GoFlow2 | Monitoring LXC | Receives NetFlow on UDP 2055 and decodes it to JSON |
| Vector | Monitoring LXC | Batches GoFlow2's JSON and inserts it into ClickHouse |
| ClickHouse | Monitoring LXC | Stores flow records for 30 days and answers top-N queries fast |
| Grafana | Monitoring LXC | Dashboards for both: Prometheus for resources, ClickHouse for traffic |

### Resource budget

The LXC is capped at 3 GB RAM and 2 cores and normally uses about 1.5–2 GB. ClickHouse is the largest piece and is limited to about 1.2 GB (Part 5). softflowd adds about 10 MB per node.

### Placeholders

| Placeholder | Meaning | Example |
| --- | --- | --- |
| `MON_IP` | Static IP of the monitoring LXC | `192.168.1.60` |
| `GATEWAY` | LAN gateway | `192.168.1.1` |
| `LAN_CIDR` | Your LAN range, used to tell egress from ingress | `192.168.1.0/24` |
| `PVE01_IP`, `PVE02_IP`, `PVE03_IP` | Proxmox node IPs |  |
| `MCDBE_IP` | Minecraft VM IP (optional backup alert) |  |
| `CTID` | Proxmox ID of the monitoring LXC | `220` |

### Ports

| Port | Service | Reachable from |
| --- | --- | --- |
| 3000/tcp | Grafana | Your LAN (the one page you open) |
| 9090/tcp | Prometheus | Your LAN (optional) |
| 2055/udp | GoFlow2 (NetFlow in) | The three nodes |
| 9100/tcp | node\_exporter | The monitoring LXC |
| 9221, 8123, 9000/tcp | pve-exporter, ClickHouse | Inside the LXC only |

## Part 1: Create the monitoring LXC on pve02

The container lives on pve02's 256 GB SSD, never on the torrent HDD: Prometheus and ClickHouse do many small writes, and the HDD is busy with seeding.

On pve02, download a Debian 13 template if you don't have one (`pveam update`, then `pveam available --section system | grep debian`, then `pveam download local <name>`), and create the container:

```bash
CTID=220
pct create $CTID local:vztmpl/debian-13-standard_<version>_amd64.tar.zst \
  --hostname monitor \
  --unprivileged 1 --features nesting=1 \
  --cores 2 --memory 3072 --swap 512 \
  --rootfs local-lvm:40 \
  --net0 name=eth0,bridge=vmbr0,ip=MON_IP/24,gw=GATEWAY \
  --onboot 1 --password
pct start $CTID
pct enter $CTID
```

- `local-lvm` must be storage on the SSD; use its real name if different.
- 40 GB covers 90 days of metrics (a few GB) plus 30 days of flows. Torrent seeding is the main driver of flow volume; Part 10 shows how to check usage.

Inside the container:

```bash
apt update && apt full-upgrade -y
apt install -y curl gnupg ca-certificates apt-transport-https python3-venv
dpkg-reconfigure tzdata
```

## Part 2: Prepare the Proxmox nodes

Each node needs a read-only API token for pve-exporter and node\_exporter for host detail.

### 2.1 Read-only API token

The token uses Proxmox's built-in **PVEAuditor** role, which can read everything and change nothing.

- **If the three nodes are one Proxmox cluster:** users and tokens are shared, so run this once on any node.
- **If they are standalone:** run it on each node; each gives its own secret.

```bash
pveum user add prometheus@pve --comment "Prometheus read-only"
pveum acl modify / --users prometheus@pve --roles PVEAuditor
pveum user token add prometheus@pve exporter --privsep 0
```

The last command prints the token secret once. Save it; Part 3 needs it.

### 2.2 node\_exporter on each node

Run on pve01, pve02 and pve03:

```bash
apt install -y prometheus-node-exporter
systemctl status prometheus-node-exporter --no-pager
curl -s localhost:9100/metrics | head
```

It listens on port 9100. If you use the Proxmox firewall, allow TCP 9100 from `MON_IP` only.

### 2.3 Optional: alert when the Minecraft backup fails

Install node\_exporter on mcdbe too, with the systemd collector watching the backup unit. Prometheus can then alert when `mc-backup.service` fails (Part 4).

```bash
sudo apt install -y prometheus-node-exporter
echo 'ARGS="--collector.systemd --collector.systemd.unit-include=mc-backup\\..*"' | sudo tee /etc/default/prometheus-node-exporter
sudo systemctl restart prometheus-node-exporter
curl -s localhost:9100/metrics | grep mc-backup
```

## Part 3: pve-exporter in the LXC

pve-exporter runs in the monitoring LXC and queries each node's API on demand when Prometheus scrapes it. It listens only on localhost.

### 3.1 Install

```bash
useradd -r -s /usr/sbin/nologin pve-exporter
python3 -m venv /opt/pve-exporter
/opt/pve-exporter/bin/pip install prometheus-pve-exporter
mkdir -p /etc/pve-exporter
```

### 3.2 Credentials

`/etc/pve-exporter/pve.yml`, **cluster version** (one token):

```yaml
default:
  user: prometheus@pve
  token_name: exporter
  token_value: "TOKEN_SECRET"
  verify_ssl: false
```

**Standalone version** (one module per node, each with its own secret):

```yaml
pve01:
  user: prometheus@pve
  token_name: exporter
  token_value: "PVE01_SECRET"
  verify_ssl: false
pve02:
  user: prometheus@pve
  token_name: exporter
  token_value: "PVE02_SECRET"
  verify_ssl: false
pve03:
  user: prometheus@pve
  token_name: exporter
  token_value: "PVE03_SECRET"
  verify_ssl: false
```

`verify_ssl: false` accepts Proxmox's self-signed certificates.

```bash
chown root:pve-exporter /etc/pve-exporter/pve.yml
chmod 640 /etc/pve-exporter/pve.yml
```

### 3.3 systemd service

`/etc/systemd/system/pve-exporter.service`:

```ini
[Unit]
Description=Prometheus Proxmox VE exporter
After=network-online.target
Wants=network-online.target

[Service]
User=pve-exporter
ExecStart=/opt/pve-exporter/bin/pve_exporter \
  --config.file /etc/pve-exporter/pve.yml \
  --web.listen-address 127.0.0.1:9221
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

```bash
systemctl daemon-reload
systemctl enable --now pve-exporter
# Test (cluster version; standalone: module=pve01)
curl -s "http://127.0.0.1:9221/pve?target=PVE01_IP&module=default&cluster=1&node=1" | grep pve_up | head
```

## Part 4: Prometheus

Prometheus scrapes pve-exporter and node\_exporter every 30 seconds, keeps 90 days, and evaluates the alert rules.

### 4.1 Install and set retention

```bash
apt install -y --no-install-recommends prometheus
echo 'ARGS="--storage.tsdb.retention.time=90d"' > /etc/default/prometheus
mkdir -p /etc/prometheus/rules
```

### 4.2 Scrape config

Replace `/etc/prometheus/prometheus.yml` with this **cluster version**. It reads guest metrics once (cluster-wide) and node metrics from each node:

```yaml
global:
  scrape_interval: 30s
  evaluation_interval: 30s

rule_files:
  - /etc/prometheus/rules/*.yml

scrape_configs:
  - job_name: prometheus
    static_configs:
      - targets: ['localhost:9090']

  # VMs and LXCs across the whole cluster, read via one node
  - job_name: pve-cluster
    metrics_path: /pve
    params:
      module: [default]
      cluster: ['1']
      node: ['0']
    static_configs:
      - targets: ['PVE01_IP']
    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [__param_target]
        target_label: instance
      - target_label: __address__
        replacement: 127.0.0.1:9221

  # Per-node metrics, from every node
  - job_name: pve-node
    metrics_path: /pve
    params:
      module: [default]
      cluster: ['0']
      node: ['1']
    static_configs:
      - targets: ['PVE01_IP', 'PVE02_IP', 'PVE03_IP']
    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [__param_target]
        target_label: instance
      - target_label: __address__
        replacement: 127.0.0.1:9221

  - job_name: node
    static_configs:
      - targets: ['PVE01_IP:9100']
        labels: {host: pve01}
      - targets: ['PVE02_IP:9100']
        labels: {host: pve02}
      - targets: ['PVE03_IP:9100']
        labels: {host: pve03}
      - targets: ['MCDBE_IP:9100']      # optional, Part 2.3
        labels: {host: mcdbe}
```

**Standalone version:** replace the two `pve-*` jobs with one job that picks each node's module from Part 3.2:

```yaml
  - job_name: pve
    metrics_path: /pve
    params:
      cluster: ['1']
      node: ['1']
    static_configs:
      - targets: ['PVE01_IP']
        labels: {__param_module: pve01}
      - targets: ['PVE02_IP']
        labels: {__param_module: pve02}
      - targets: ['PVE03_IP']
        labels: {__param_module: pve03}
    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [__param_target]
        target_label: instance
      - target_label: __address__
        replacement: 127.0.0.1:9221
```

### 4.3 Alert rules

`/etc/prometheus/rules/homelab.yml`:

```yaml
groups:
  - name: homelab
    rules:
      - alert: ScrapeTargetDown
        expr: up == 0
        for: 5m
        annotations:
          summary: "{{ $labels.job }} target {{ $labels.instance }} is unreachable"

      - alert: GuestDown
        # Only guests set to start on boot, so intentionally stopped ones stay quiet
        expr: pve_up{id=~"(qemu|lxc)/.*"} == 0 and on(id) pve_onboot_status == 1
        for: 5m
        annotations:
          summary: "{{ $labels.id }} is not running"

      - alert: HostDiskAlmostFull
        expr: node_filesystem_avail_bytes{fstype!~"tmpfs|overlay|squashfs"} / node_filesystem_size_bytes < 0.10
        for: 15m
        annotations:
          summary: "{{ $labels.host }} {{ $labels.mountpoint }} has under 10% free"

      - alert: LxcDiskAlmostFull
        # Proxmox reports real disk usage for LXCs only, not VMs
        expr: pve_disk_usage_bytes{id=~"lxc/.*"} / pve_disk_size_bytes > 0.90
        for: 15m
        annotations:
          summary: "{{ $labels.id }} disk is over 90% full"

      - alert: HostMemoryHigh
        expr: 1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes > 0.90
        for: 15m
        annotations:
          summary: "{{ $labels.host }} memory over 90%"

      - alert: MinecraftBackupFailed
        expr: node_systemd_unit_state{name="mc-backup.service", state="failed"} == 1
        annotations:
          summary: "The nightly Minecraft backup failed on mcdbe"
```

### 4.4 Start and check

```bash
promtool check config /etc/prometheus/prometheus.yml
systemctl restart prometheus
```

Open `http://MON_IP:9090/targets`: every target should show **UP**. Firing alerts appear at `/alerts` and on the Grafana alert panel. Notifications to your phone or email (Alertmanager) can be added later.

## Part 5: ClickHouse

ClickHouse stores the flow records. Out of the box it is sized for big servers, so this part caps its memory, turns off its heavy internal logs, and creates one table that deletes rows after 30 days.

### 5.1 Install

```bash
curl -fsSL 'https://packages.clickhouse.com/rpm/lts/repodata/repomd.xml.key' \
  | gpg --dearmor -o /usr/share/keyrings/clickhouse-keyring.gpg
ARCH=$(dpkg --print-architecture)
echo "deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg arch=${ARCH}] https://packages.clickhouse.com/deb stable main" \
  > /etc/apt/sources.list.d/clickhouse.list
apt update
apt install -y clickhouse-server clickhouse-client
```

The installer asks for a password for the `default` user. Set one and keep it; you use it for admin tasks below. ClickHouse listens on localhost only by default; keep it that way.

### 5.2 Limit memory and internal logging

`/etc/clickhouse-server/config.d/small-server.xml`:

```xml
<clickhouse>
  <!-- Hard cap for the whole server, about 1.2 GB -->
  <max_server_memory_usage>1200000000</max_server_memory_usage>
  <mark_cache_size>268435456</mark_cache_size>
  <uncompressed_cache_size>134217728</uncompressed_cache_size>

  <!-- Internal log tables that grow and use memory; not needed here -->
  <trace_log remove="1"/>
  <text_log remove="1"/>
  <metric_log remove="1"/>
  <asynchronous_metric_log remove="1"/>
  <query_log remove="1"/>
  <query_thread_log remove="1"/>
  <part_log remove="1"/>
  <processors_profile_log remove="1"/>
</clickhouse>
```

### 5.3 Users for Vector and Grafana

Make a password hash for each user (repeat for both):

```bash
PASS=$(openssl rand -hex 16); echo "password: $PASS"
echo -n "$PASS" | sha256sum | cut -d' ' -f1
```

`/etc/clickhouse-server/users.d/flows.xml`:

```xml
<clickhouse>
  <profiles>
    <default>
      <max_threads>2</max_threads>
    </default>
  </profiles>
  <users>
    <vector>
      <password_sha256_hex>VECTOR_HASH</password_sha256_hex>
      <networks><ip>127.0.0.1</ip><ip>::1</ip></networks>
      <profile>default</profile>
      <quota>default</quota>
      <grants><query>GRANT INSERT ON netflow.flows</query></grants>
    </vector>
    <grafana>
      <password_sha256_hex>GRAFANA_HASH</password_sha256_hex>
      <networks><ip>127.0.0.1</ip><ip>::1</ip></networks>
      <profile>default</profile>
      <quota>default</quota>
      <grants><query>GRANT SELECT ON netflow.*</query></grants>
    </grafana>
  </users>
</clickhouse>
```

`max_threads` 2 stops one big query from using every core. Vector can only insert into the flows table; Grafana can only read.

```bash
chown -R clickhouse:clickhouse /etc/clickhouse-server/config.d /etc/clickhouse-server/users.d
systemctl enable --now clickhouse-server
systemctl restart clickhouse-server
```

### 5.4 The flows table

```bash
clickhouse-client --password
```

```sql
CREATE DATABASE IF NOT EXISTS netflow;

CREATE TABLE netflow.flows
(
    time_received_ns   UInt64,
    time_flow_start_ns UInt64,
    time_flow_end_ns   UInt64,
    sampler_address    LowCardinality(String),  -- which node exported the flow
    type               LowCardinality(String),
    etype              LowCardinality(String),  -- IPv4 / IPv6
    proto              LowCardinality(String),  -- TCP / UDP / ICMP ...
    src_addr           String,
    dst_addr           String,
    src_port           UInt16,
    dst_port           UInt16,
    bytes              UInt64,
    packets            UInt64,
    ts DateTime MATERIALIZED toDateTime(intDiv(time_received_ns, 1000000000))
)
ENGINE = MergeTree
PARTITION BY toYYYYMMDD(ts)
ORDER BY (ts, sampler_address, src_addr, dst_addr)
TTL ts + INTERVAL 30 DAY DELETE
SETTINGS ttl_only_drop_parts = 1;
```

The column names match GoFlow2's JSON output, so rows insert with no conversion. Daily partitions plus `ttl_only_drop_parts` mean old data is removed by dropping whole days, which is cheap. Change `30 DAY` to keep more or less.

## Part 6: Flow pipeline (GoFlow2 → Vector → ClickHouse)

GoFlow2 listens for NetFlow on UDP 2055 and prints one JSON record per flow. Vector reads those records, batches them, and inserts them into ClickHouse. One systemd service runs both, joined by a pipe, so no intermediate file grows or needs rotating.

### 6.1 Install GoFlow2

Download the latest `amd64.deb` from the [GoFlow2 releases page](https://github.com/netsampler/goflow2/releases) and install it:

```bash
cd /tmp
curl -LO https://github.com/netsampler/goflow2/releases/download/vX.Y.Z/goflow2_X.Y.Z_amd64.deb   # exact name from the page
apt install -y ./goflow2_X.Y.Z_amd64.deb
command -v goflow2          # note the path for 6.4
systemctl disable --now goflow2 2>/dev/null || true   # in case the package ships its own service
```

If a release has no `.deb`, download the `linux-amd64` binary and install it as `/usr/local/bin/goflow2`.

### 6.2 Install Vector

```bash
bash -c "$(curl -L https://setup.vector.dev)"
apt install -y vector
systemctl disable --now vector      # the pipeline service runs Vector instead
```

### 6.3 Vector config

`/etc/vector/flows.env` (then `chmod 640` and `chown root:vector`):

```bash
CLICKHOUSE_VECTOR_PASSWORD=the_vector_password_from_5.3
```

`/etc/vector/flows.yaml`:

```yaml
data_dir: /var/lib/vector

sources:
  goflow:
    type: stdin

transforms:
  flows:
    type: remap
    inputs: [goflow]
    drop_on_error: true
    source: |
      . = object!(parse_json!(string!(.message)))

sinks:
  clickhouse:
    type: clickhouse
    inputs: [flows]
    endpoint: http://127.0.0.1:8123
    database: netflow
    table: flows
    skip_unknown_fields: true
    auth:
      strategy: basic
      user: vector
      password: ${CLICKHOUSE_VECTOR_PASSWORD}
    batch:
      max_events: 5000
      timeout_secs: 5
```

Each JSON line is parsed into an event; fields with no matching column are skipped. A batch is sent every 5 seconds or every 5,000 flows, whichever comes first.

### 6.4 The pipeline service

`/etc/systemd/system/flow-pipeline.service` (adjust the goflow2 path if `command -v` showed a different one):

```ini
[Unit]
Description=NetFlow pipeline: GoFlow2 -> Vector -> ClickHouse
After=network-online.target clickhouse-server.service
Wants=network-online.target
Requires=clickhouse-server.service

[Service]
User=vector
Group=vector
EnvironmentFile=/etc/vector/flows.env
ExecStart=/bin/bash -o pipefail -c '/usr/bin/goflow2 -listen netflow://:2055 -format json | /usr/bin/vector --config /etc/vector/flows.yaml'
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

```bash
systemctl daemon-reload
systemctl enable --now flow-pipeline
journalctl -u flow-pipeline -f       # leave open while doing Part 7
```

## Part 7: softflowd on each Proxmox node

softflowd watches `vmbr0`, the bridge every VM and LXC on the node uses, so it sees each guest's internet traffic and the traffic between guests on the same node. It exports NetFlow v9 records, one per direction, to GoFlow2.

On pve01, pve02 and pve03:

```bash
apt install -y softflowd
```

Edit `/etc/softflowd/default.conf` so it contains exactly:

```bash
interface='vmbr0'
options='-n MON_IP:2055 -v 9 -t maxlife=300 not udp port 2055'
```

- `-n MON_IP:2055` sends records to the monitoring LXC.
- `-v 9` uses NetFlow v9, which includes IPv6.
- `-t maxlife=300` reports long connections (torrent peers, the VPN tunnel, Minecraft players) every 5 minutes instead of only when they end, so graphs stay current.
- `not udp port 2055` is a capture filter: softflowd ignores the NetFlow traffic itself, so it doesn't record its own exports.

```bash
systemctl restart softflowd@default
systemctl status softflowd@default --no-pager
softflowctl -c /run/softflowd/default.ctl statistics    # flows tracked and exported
```

Within a minute or two the `flow-pipeline` log in the LXC should stay quiet (no errors), and rows should appear:

```bash
clickhouse-client --password -q "SELECT sampler_address, count(), formatReadableSize(sum(bytes)) FROM netflow.flows GROUP BY sampler_address"
```

Each node's IP should appear as a `sampler_address`.

## Part 8: Grafana

Grafana is the one page you open: `http://MON_IP:3000`. It reads Prometheus for resources and ClickHouse for traffic.

### 8.1 Install

```bash
mkdir -p /etc/apt/keyrings
curl -fsSL https://apt.grafana.com/gpg.key | gpg --dearmor -o /etc/apt/keyrings/grafana.gpg
echo "deb [signed-by=/etc/apt/keyrings/grafana.gpg] https://apt.grafana.com stable main" \
  > /etc/apt/sources.list.d/grafana.list
apt update && apt install -y grafana
grafana-cli plugins install grafana-clickhouse-datasource
systemctl enable --now grafana-server
```

Log in as `admin` / `admin` and set a new password.

### 8.2 Data sources

Connections → Data sources → Add:

| Data source | Settings |
| --- | --- |
| Prometheus | URL `http://localhost:9090` |
| ClickHouse | Server `localhost`, port `9000`, protocol Native, user `grafana`, password from 5.3, default database `netflow` |

### 8.3 Resource dashboards

Dashboards → New → Import, enter the ID, pick the Prometheus data source:

| ID | Dashboard | Shows |
| --- | --- | --- |
| 10347 | Proxmox via Prometheus | Every node, VM and LXC: CPU, RAM, disk, network in/out |
| 1860 | Node Exporter Full | Host detail per node: filesystems, load, temperatures |

If an ID doesn't match, search grafana.com/dashboards for the name.

### 8.4 Traffic dashboard

Create a new dashboard with the ClickHouse data source and add one panel per query below (SQL editor). Replace `LAN_CIDR` with your range. "Egress" means a LAN address talking to a non-LAN address; LAN-to-LAN traffic is left out, which also avoids counting node-to-node traffic twice.

**Egress and ingress per VM** (Table panel):

```sql
SELECT ip,
       formatReadableSize(sum(egress))  AS egress,
       formatReadableSize(sum(ingress)) AS ingress
FROM (
    SELECT src_addr AS ip, bytes AS egress, 0 AS ingress
    FROM netflow.flows
    WHERE $__timeFilter(ts)
      AND isIPAddressInRange(src_addr, 'LAN_CIDR')
      AND NOT isIPAddressInRange(dst_addr, 'LAN_CIDR')
    UNION ALL
    SELECT dst_addr, 0, bytes
    FROM netflow.flows
    WHERE $__timeFilter(ts)
      AND isIPAddressInRange(dst_addr, 'LAN_CIDR')
      AND NOT isIPAddressInRange(src_addr, 'LAN_CIDR')
)
GROUP BY ip
ORDER BY sum(egress) + sum(ingress) DESC
```

**Top destinations** (Table panel):

```sql
-- Each row is one remote address + port, with data sent to it and received from it
SELECT if(isIPAddressInRange(src_addr, 'LAN_CIDR'), dst_addr, src_addr) AS remote,
       proto,
       if(isIPAddressInRange(src_addr, 'LAN_CIDR'), dst_port, src_port) AS remote_port,
       formatReadableSize(sumIf(bytes, isIPAddressInRange(src_addr, 'LAN_CIDR')))     AS sent,
       formatReadableSize(sumIf(bytes, NOT isIPAddressInRange(src_addr, 'LAN_CIDR'))) AS received,
       groupUniqArray(3)(if(isIPAddressInRange(src_addr, 'LAN_CIDR'), src_addr, dst_addr)) AS vms
FROM netflow.flows
WHERE $__timeFilter(ts)
  AND isIPAddressInRange(src_addr, 'LAN_CIDR') != isIPAddressInRange(dst_addr, 'LAN_CIDR')
GROUP BY remote, proto, remote_port
ORDER BY sum(bytes) DESC
LIMIT 50
```

**Top services by port and protocol** (Bar chart or Table). The lower of the two ports is usually the service port (443, 25565, 51820), so this groups both directions of a connection together:

```sql
SELECT proto,
       least(src_port, dst_port)       AS service_port,
       formatReadableSize(sum(bytes))  AS data,
       count()                         AS flows
FROM netflow.flows
WHERE $__timeFilter(ts)
GROUP BY proto, service_port
ORDER BY sum(bytes) DESC
LIMIT 20
```

**Internet traffic over time per VM** (Time series panel):

```sql
SELECT $__timeInterval(ts) AS time,
       src_addr            AS vm,
       sum(bytes)          AS bytes_out
FROM netflow.flows
WHERE $__timeFilter(ts)
  AND isIPAddressInRange(src_addr, 'LAN_CIDR')
  AND NOT isIPAddressInRange(dst_addr, 'LAN_CIDR')
GROUP BY time, vm
ORDER BY time
```

Set the panel unit to bytes (Standard options → Unit → Data → bytes). For an ingress version, swap `src_addr` and `dst_addr`.

To filter every panel by one VM, add a dashboard variable `vm` with the query `SELECT DISTINCT src_addr FROM netflow.flows WHERE isIPAddressInRange(src_addr, 'LAN_CIDR')`, then add `AND (src_addr = '${vm}' OR dst_addr = '${vm}')` to each query.

### 8.5 Alerts panel

On a home dashboard, add an **Alert list** panel to see firing Prometheus alerts from Part 4.3 at a glance.

## Part 9 (later, optional): See real torrent peers through the VPN

**Skip this for now.** With the VPN running inside the torrent VM, pve02's softflowd sees only one encrypted connection: torrent VM ↔ VPN server. A second softflowd *inside* the VM, on the tunnel interface, sees traffic before encryption: the VPN-assigned address ↔ each peer's IP and port.

### 9.1 Install in the torrent VM

```bash
sudo apt install -y softflowd
```

`/etc/softflowd/default.conf`, using `wg0` for WireGuard or `tun0` for OpenVPN:

```bash
interface='wg0'
options='-n MON_IP:2055 -v 9 -t maxlife=300'
```

```bash
sudo systemctl restart softflowd@default
```

### 9.2 Let the records reach the LAN

The records go to `MON_IP` over the LAN, outside the tunnel. A plain `wg-quick` setup normally allows this, because the LAN route stays more specific than the tunnel's default route. A **kill switch** that blocks all non-tunnel traffic needs one exception: outbound UDP to `MON_IP` port 2055 on the VM's LAN interface. VPN containers such as Gluetun have a setting for allowed outbound subnets.

### 9.3 Reading the results

- Tunnel records have the torrent VM's LAN IP as `sampler_address`, so filter peer views with `sampler_address = 'TORRENT_VM_IP'`.
- The VPN-assigned address is not in `LAN_CIDR`, so the egress/ingress queries in Part 8.4 ignore tunnel records automatically, and torrent traffic is not counted twice.
- For a "top peers" panel, use the top destinations query with `WHERE sampler_address = 'TORRENT_VM_IP'` instead of the `LAN_CIDR` conditions.
- Peer IPs stay on your monitoring LXC; nothing is sent outside your network.

## Part 10: Verify and maintain

### Checklist

- [ ] Monitoring LXC running on pve02's SSD, 3 GB / 2 cores (Part 1)
- [ ] API token created, node\_exporter on all three nodes (Part 2)
- [ ] pve-exporter answers on 127.0.0.1:9221 (Part 3)
- [ ] All targets UP at `http://MON_IP:9090/targets` (Part 4)
- [ ] ClickHouse running with the memory cap and the `netflow.flows` table (Part 5)
- [ ] `flow-pipeline` running with no errors in its log (Part 6)
- [ ] Rows arriving from all three `sampler_address` values (Part 7)
- [ ] Proxmox and Node Exporter dashboards imported, traffic panels built (Part 8)

### Health commands

```bash
# Memory per service inside the LXC
systemd-cgtop -m --depth=1 -n 1

# Disk used by flows and by Prometheus
clickhouse-client --password -q "SELECT formatReadableSize(sum(bytes_on_disk)) FROM system.parts WHERE database='netflow' AND active"
du -sh /var/lib/prometheus

# Flow rows per day (TTL working = no more than ~30 days)
clickhouse-client --password -q "SELECT toDate(ts) d, count() FROM netflow.flows GROUP BY d ORDER BY d"
```

### Gotchas

- **Counts are flow totals, not live speed.** Long connections are reported every 5 minutes (`maxlife=300`), so a time-series panel shows traffic in 5-minute steps rather than second by second. Per-VM bandwidth from Prometheus (Proxmox dashboard) is the smoother live view.
- **Node-to-node traffic is seen twice,** once on each node's bridge (for example the nightly Minecraft backup from pve03 to pve01). The Part 8.4 queries skip LAN-to-LAN traffic, so internet totals stay correct.
- **The VPN hides peers** until Part 9 is done; until then torrent traffic shows as one large flow to the VPN server.
- **Guest-to-guest traffic on one node** is visible here, unlike with switch mirroring.
- **If ClickHouse hits its memory cap,** large queries fail with a memory error instead of slowing the LXC. Narrow the time range, or raise `max_server_memory_usage` and the LXC's RAM together.
- **If pve02 is down, monitoring is down.** Nothing alerts about pve02 itself.
- **Upgrades:** `apt upgrade` covers Prometheus, ClickHouse, Grafana, Vector and softflowd. Upgrade pve-exporter with `/opt/pve-exporter/bin/pip install -U prometheus-pve-exporter`, and GoFlow2 by installing a newer `.deb`.

## Sources

- [prometheus-pve-exporter README](https://github.com/prometheus-pve/prometheus-pve-exporter)
- [GoFlow2 README](https://github.com/netsampler/goflow2)
- [ClickHouse install on Debian/Ubuntu](https://clickhouse.com/docs/install/debian_ubuntu)
- [Vector APT install](https://vector.dev/docs/setup/installation/package-managers/apt/)
- [Vector ClickHouse sink](https://vector.dev/docs/reference/configuration/sinks/clickhouse/)
- [softflowd Debian README](https://metadata-backend.ftp-master.debian.org/changelogs/main/s/softflowd/stable_README.Debian)
- [Grafana install on Debian](https://grafana.com/docs/grafana/latest/setup-grafana/installation/debian/)
