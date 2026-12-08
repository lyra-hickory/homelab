# LXC Monitoring Setup

## LXC Setup

### Check the available drives

```
pvesm status
```

### Update the image repo

```
pveam update
```

### List available LXC containers

```
pveam available --section system
```

### Download locally the image

```
pveam download local <image>
```

### Create the LXC

```
pct create 201 local:vztmpl/debian-13-standard_13.6-1_amd64.tar.zst \
  --hostname monitor \
  --unprivileged 1 --features nesting=1 \
  --cores 2 --memory 3072 --swap 512 \
  --rootfs local-lvm:40 \
  --net0 name=eth0,bridge=vmbr0,ip=192.168.0.60/24,gw=192.168.0.1 \
  --onboot 1 --password
```

### Access the LXC

```
pct list
```

```
pct start 201
```

```
pct enter 201
```

### Update and install dependencies

```
apt update && apt upgrade -y
```

```
apt install -y curl gnupg ca-certificates apt-transport-https python3-venv
```

### Reconfigure timezone

```
dpkg-reconfigure tzdata
```

