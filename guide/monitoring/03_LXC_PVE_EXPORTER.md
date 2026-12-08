# pve-exporter in the LXC container

## Installation

```
useradd -r -s /usr/sbin/nologin pve-exporter
```

```
python3 -m venv /opt/pve-exporter
```

```
/opt/pve-exporter/bin/pip install prometheus-pve-exporter
```

```
mkdir -p /etc/pve-exporter
```

## Credentials

```
# /etc/pve-exporter/pve.yml
pve01:
  user: monitor@pve
  token_name: exporter
  token_value: "PVE01_SECRET"
  verify_ssl: false
pve02:
  user: monitor@pve
  token_name: exporter
  token_value: "PVE02_SECRET"
  verify_ssl: false
pve03:
  user: monitor@pve
  token_name: exporter
  token_value: "PVE03_SECRET"
  verify_ssl: false
```

Replace `token_value` with the previously captured secret

```
chown root:pve-exporter /etc/pve-exporter/pve.yml
```

```
chmod 640 /etc/pve-exporter/pve.yml
```

## systemd service

```
# /etc/systemd/system/pve-exporter.service
[Unit]
Description=Prometheus Proxmox VE exporter
After=network-online.target
Wants=network-online.target

[Service]
User=pve-exporter
ExecStart=/opt/pve-exporter/bin/pve_exporter --config.file /etc/pve-exporter/pve.yml --web.listen-address 127.0.0.1:9221
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

```
systemctl daemon-reload
```

```
systemctl enable --now pve-exporter
```

Test

```
curl -s "http://127.0.0.1:9221/pve?target=192.168.0.52&module=pve02"
```

