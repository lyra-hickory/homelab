# Prometheus Setup on the LXC

## Installation

```
apt install -y --no-install-recommends prometheus
```

Set the data retention at 90d

```
echo 'ARGS="--storage.tsdb.retention.time=90d"' > /etc/default/prometheus
```

```
mkdir -p /etc/prometheus/rules
```

## Scrape Config

```
# etc/prometheus/prometheus.yml
global:
  scrape_interval: 30s
  evaluation_interval: 30s

rule_files:
  - /etc/prometheus/rules/*.yml

scrape_configs:
  # Prometheus watching itself
  - job_name: prometheus
    static_configs:
      - targets: ['localhost:9090']

  # Proxmox API via pve-exporter: one entry per standalone node,
  # each using its own module (token) from /etc/pve-exporter/pve.yml
  - job_name: pve
    metrics_path: /pve
    params:
      cluster: ['1']
      node: ['1']
    static_configs:
      - targets: ['192.168.0.51']
        labels:
          __param_module: pve01
      - targets: ['192.168.0.52']
        labels:
          __param_module: pve02
      - targets: ['192.168.0.53']
        labels:
          __param_module: pve03
    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [__param_target]
        target_label: instance
      - target_label: __address__
        replacement: 127.0.0.1:9221

  # node_exporter on each Proxmox host
  - job_name: node
    static_configs:
      - targets: ['192.168.0.51:9100']
        labels:
          host: pve01
      - targets: ['192.168.0.52:9100']
        labels:
          host: pve02
      - targets: ['192.168.0.53:9100']
        labels:
          host: pve03
```

## Alert Rules

```
# /etc/prometheus/rules/homelab.yml
groups:
  - name: homelab
    rules:

      # A scrape target (node_exporter, pve-exporter, Prometheus) stopped answering
      - alert: ScrapeTargetDown
        expr: up == 0
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "{{ $labels.job }} target {{ $labels.instance }} is unreachable"

      # A VM or LXC that is set to start on boot is not running.
      # Guests you stopped on purpose without "start on boot" stay quiet.
      - alert: GuestDown
        expr: pve_up{id=~"(qemu|lxc)/.*"} == 0 and on(id) pve_onboot_status == 1
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "{{ $labels.id }} on {{ $labels.instance }} is not running"

      # A filesystem on a Proxmox host has less than 10% free
      - alert: HostDiskAlmostFull
        expr: node_filesystem_avail_bytes{fstype!~"tmpfs|overlay|squashfs"} / node_filesystem_size_bytes < 0.10
        for: 15m
        labels:
          severity: warning
        annotations:
          summary: "{{ $labels.host }} {{ $labels.mountpoint }} has under 10% free"

      # An LXC's disk is over 90% full (Proxmox only reports real usage for LXCs, not VMs)
      - alert: LxcDiskAlmostFull
        expr: pve_disk_usage_bytes{id=~"lxc/.*"} / pve_disk_size_bytes > 0.90
        for: 15m
        labels:
          severity: warning
        annotations:
          summary: "{{ $labels.id }} disk is over 90% full"

      # A host has had less than 10% RAM available for 15 minutes
      - alert: HostMemoryHigh
        expr: 1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes > 0.90
        for: 15m
        labels:
          severity: warning
        annotations:
          summary: "{{ $labels.host }} memory use is over 90%"

      # A host's CPU has been over 90% busy for 15 minutes
      - alert: HostCpuHigh
        expr: 1 - avg by (host) (rate(node_cpu_seconds_total{mode="idle"}[5m])) > 0.90
        for: 15m
        labels:
          severity: warning
        annotations:
          summary: "{{ $labels.host }} CPU has been over 90% for 15 minutes"

      # Security updates have been waiting for more than a day
      - alert: SecurityUpdatesPending
        expr: sum by (host) (apt_upgrades_pending{origin=~".*security.*"}) > 0
        for: 24h
        labels:
          severity: info
        annotations:
          summary: "{{ $labels.host }} has {{ $value }} security updates pending"
```

### Check and start Prometheus

```
promtool check config /etc/prometheus/prometheus.yml
```

```
systemctl restart prometheus
```

