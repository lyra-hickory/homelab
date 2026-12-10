# Adding Clickhouse to LXC

## Installing Clickhouse

```
curl -fsSL 'https://packages.clickhouse.com/rpm/lts/repodata/repomd.xml.key' \
      | gpg --dearmor -o /usr/share/keyrings/clickhouse-keyring.gpg
```

```
ARCH=$(dpkg --print-architecture)
```

```
echo "deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg arch=$(dpkg --print-architecture)] https://packages.clickhouse.com/deb stable main" > /etc/apt/sources.list.d/clickhouse.list
```

```
apt update
```

```
apt install -y clickhouse-server clickhouse-client
```

## Limit memory and internal logging

```
# /etc/clickhouse-server/config.d/small-server.xml
<clickhouse>
  <max_server_memory_usage>1200000000</max_server_memory_usage>
  <mark_cache_size>268435456</mark_cache_size>
  <uncompressed_cache_size>134217728</uncompressed_cache_size>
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

### chown the file for privacy

```
chown clickhouse:clickhouse /etc/clickhouse-server/config.d/small-server.xml
```

```
systemctl restart clickhouse-server
```

### Verify Clickhouse is running

```
systemctl status clickhouse-server --no-pager
```

```
clickhouse-client --password -q "SELECT version()"
```

## Setting up Grafana and Vector users

```
PASS=$(openssl rand -hex 16); echo "password: $PASS"; echo -n "$PASS" | sha256sum | cut -d' ' -f1
```

```
#/etc/clickhouse-server/users.d/flows.xml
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

### chown the file for privacy

```
chown clickhouse:clickhouse /etc/clickhouse-server/users.d/flows.xml
```

```
chmod 640 /etc/clickhouse-server/users.d/flows.xml
```

```
head -1 /etc/clickhouse-server/users.d/flows.xml
```

```
systemctl restart clickhouse-server
```

### Verify it's applied

```
clickhouse-client --user vector  --password -q "SELECT currentUser()"
```

```
clickhouse-client --user grafana --password -q "SELECT currentUser()"
```

## Creating the table

```
CREATE DATABASE IF NOT EXISTS netflow;
```

```
CREATE TABLE netflow.flows
(
    time_received_ns   UInt64,
    time_flow_start_ns UInt64,
    time_flow_end_ns   UInt64,
    sampler_address    LowCardinality(String), -- which node exported the flow
    type               LowCardinality(String),
    etype              LowCardinality(String), -- IPv4 / IPv6
    proto              LowCardinality(String), -- TCP / UDP / ICMP ...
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

### Verify

```
SHOW CREATE TABLE netflow.flows;
```

## (Optional) E2E test

```
# Insert a fake flow as vector
clickhouse-client --user vector --password -q "INSERT INTO netflow.flows (time_received_ns, src_addr, dst_addr, proto, bytes) VALUES (toUnixTimestamp(now()) * 1000000000, '192.168.0.99', '1.1.1.1', 'TCP', 1234)"

# Read it back as grafana
clickhouse-client --user grafana --password -q "SELECT ts, src_addr, dst_addr, proto, bytes FROM netflow.flows"

# Remove the test row as the admin user
clickhouse-client --password -q "TRUNCATE TABLE netflow.flows"
```

