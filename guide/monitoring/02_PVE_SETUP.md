# Preparing the Proxmox Nodes

Each nodes needs the correct user for accessing Prometheus, and the node-exporter

## Read-only API Token

### PVEAuditor

```
pveum user add monitor@pve --comment "Prometheus read-only"
```

```
pveum acl modify / --users monitor@pve --roles PVEAuditor
```

```
pveum user token add monitor@pve exporter --privsep 0
```

Save the exported token for use later.

### node_exporter

Install it

```
apt install -y prometheus-node-exporter
```

Check if the service is up

```
systemctl status prometheus-node-exporter --no-pager
```

Check if it's serving on :9100

```
curl -s localhost:9100/metrics | head
```
