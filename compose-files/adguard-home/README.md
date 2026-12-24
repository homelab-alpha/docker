# AdGuard Home

A network-wide DNS server that blocks ads and tracking.

- **Upstream project**:
  [AdGuard Home](https://github.com/AdguardTeam/AdGuardHome)
- **Documentation**:
  [AdGuard Home on homelab-alpha.nl](https://homelab-alpha.nl/docker/compose-info/adguard-home/)

## Quick Start

> [!NOTE]
>
> Requires Docker Compose 2.24.0 or later.

1. This stack uses the network of the host, so AdGuard Home uses the ports of
   the host directly. Make sure that ports 53, 80, and 3000 are free. On many
   Linux distributions `systemd-resolved` uses port 53. If another service uses
   port 80, choose another port in the setup wizard.

2. Start the stack:

   ```bash
   docker compose up -d
   ```

## Upgrade From an Older Version

> [!CAUTION]
>
> Older versions of this stack mounted the volumes on the wrong paths in the
> container. The settings of AdGuard Home are then only in the container, and
> are lost when the container is recreated. Copy them to the host before you
> start the new `compose.yml`.

Stop the container and copy the settings to the host:

```bash
docker stop adguard-home
sudo mkdir -p /docker/adguard-home/production/app/{conf,work}
sudo docker cp adguard-home:/opt/adguardhome/conf/. /docker/adguard-home/production/app/conf/
sudo docker cp adguard-home:/opt/adguardhome/work/. /docker/adguard-home/production/app/work/
```

Check that the configuration file is on the host:

```bash
sudo ls -l /docker/adguard-home/production/app/conf/AdGuardHome.yaml
```

Then start the stack with the new `compose.yml`:

```bash
docker compose up -d
```

## Default Web Access

Access the AdGuard Home web interface using the following URL:

**Setup wizard (first start only)**:

```bash
http://your-ip-address:3000
```

**Dashboard (after the setup, on the port chosen in the wizard)**:

```bash
http://your-ip-address:80
```

## Default Login Credentials

**Username**: Created during setup

**Password**: Created during setup

The setup wizard has no default credentials: you create the admin account in it.

> [!IMPORTANT]
>
> **For security reasons, it is strongly recommended to create a strong username
> and password during the setup.**
