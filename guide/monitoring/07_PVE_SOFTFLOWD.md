# softflowd on each ProxMox node

## Installation and setup

```
apt install -y softflowd
```

```
cat > /etc/softflowd/default.conf <<'EOF'
interface='vmbr0'
options='-n 192.168.60:2055 -v 9 -t maxlife=300 not udp port 2055'
EOF
```

```
systemctl restart softflowd@default
```

```
systemctl status softflowd@default --no-pager
```

```
softflowctl -c /run/softflowd/default.ctl statistics
```

## Test on LXC

```
clickhouse-client --password -q "SELECT sampler_address, count(),
  formatReadableSize(sum(bytes)) FROM netflow.flows GROUP BY sampler_address"
```

