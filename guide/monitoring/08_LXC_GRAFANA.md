# Grafana Installation

## Install

```
mkdir -p /etc/apt/keyrings
```

```
curl -fsSL https://apt.grafana.com/gpg.key | gpg --dearmor -o /etc/apt/keyrings/grafana.gpg
```

```
echo "deb [signed-by=/etc/apt/keyrings/grafana.gpg] https://apt.grafana.com stable main" > /etc/apt/sources.list.d/grafana.list
```

```
cat /etc/apt/sources.list.d/grafana.list
```

`cat` should end in `stable main`

```
apt update && apt install -y grafana
```

```
grafanac cli plugins install grafana-clickhouse-datasource
```

```
systemctl enable --now grafana-server
```

## Setup

Open `192.168.0.60:3000` and log in as admin and set the new password :)


