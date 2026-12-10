# Troubleshooting guide

## Node not picking up?

Check if the firewall is online and blocking requests

For example on pve03, you can set this up in the GUI, but here's the firewall rules in the host.fw file

```
#/etc/pve/nodes/pve03/host.fw
[RULES]

IN Ping(ACCEPT) -source 192.168.0.0/24 -log nolog # Ping from LAN
IN ACCEPT -source 192.168.0.60 -p tcp -dport 9100 -log nolog # Prometheus node_exporter
```

