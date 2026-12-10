# GoFlow2 and Vector

## Install GoFlow2

Find the latest release here:

https://github.com/netsampler/goflow2/releases

Then

```
cd /tmp
```

```
curl -LO <pkg download link>
```

If it's a executable binary then you can simply copy it

```
install -m 755 /tmp/goflow2-x.x.x-linux-amd64 /usr/local/bin/goflow2
```

```
goflow2 -v
```

### Troubleshooting

If it says `goflow2 command not found` then make sure the /usr/local/bin/ is in the path:

```
echo $PATH
```

The below means it's not included, this is normal for a pct as it doesn't follow a normal startup procedure

```
/sbin:/bin:/usr/sbin:/usr/bin
```

Fix permanently by adding it to .bashrc

```
echo 'export PATH="/usr/local/sbin:/usr/local/bin:$PATH"' >> /root/.bashrc
```

## Install Vector

Similarly, go to their github page, and download the file into /tmp

https://github.com/vectordotdev/vector/releases

```
cd /tmp
```

```
curl -LO https://github.com/vectordotdev/vector/releases/download/v0.x.x/vector_0.x.x_amd64.deb
```

However a bit differently since this is a deb version

```
apt install -y ./vector_0.63.0-1_amd64.deb
```

## Configure Vector

```
# /etc/vector/flows.yaml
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
      password: "vector.password" 
    batch:
      max_events: 5000
      timeout_secs: 5
```

```
chown root:vector /etc/vector/flows.yaml && chmod 640 /etc/vector/flows.yaml
```

Validate

```
CLICKHOUSE_VECTOR_PASSWORD=x vector validate --no-environment /etc/vector/flows.yaml
```

## Pipeline Config

```
# /etc/systemd/system/flow-pipeline.service
[Unit]
Description=NetFlow pipeline: GoFlow2 -> Vector -> ClickHouse
After=network-online.target clickhouse-server.service
Wants=network-online.target
Requires=clickhouse-server.service

[Service]
User=vector
Group=vector
ExecStart=/bin/bash -o pipefail -c '/usr/local/bin/goflow2 -listen netflow://:2055 -format json | /usr/bin/vector --config /etc/vector/flows.yaml'
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

```
systemctl daemon-reload
```

```
systemctl enable --now flow-pipeline
```

```
systemctl status flow-pipeline --no-pager
```

```
journalctl -u flow-pipeline -f
```

