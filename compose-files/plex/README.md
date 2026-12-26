# Plex Media Server

A media server for movies, series, and music, linked to your Plex account.

- **Upstream project**:
  [Plex Media Server Docker image](https://github.com/plexinc/pms-docker)
- **Documentation**:
  [Plex Media Server on homelab-alpha.nl](https://homelab-alpha.nl/docker/compose-info/plex/)

## Quick Start

> [!NOTE]
>
> Requires Docker Compose 2.24.0 or later.

1. Put your media in `/docker/media`. The stack mounts it in the container.

2. Set `IP_ADDRESS` in `.env` (Docker Compose CLI) or `stack.env` (Portainer) to
   the address of your server.

3. Get a claim token from <https://www.plex.tv/claim> and put it in
   `PLEX_CLAIM_TOKEN`. The token expires after a few minutes and is only used on
   the first start, so start the stack right after.

4. Start the stack:

   ```bash
   docker compose up -d
   ```

## Default Web Access

Access the Plex Media Server web interface using the following URL:

```bash
http://your-ip-address:32400/web
```

> [!NOTE]
>
> Port 5353/udp is also published by the [Pi-hole](../pi-hole/README.md) stack.
> When you run both stacks on one host, change the published port in one of the
> Compose files. You are responsible for checking the ports when you combine
> stacks.

## Default Login Credentials

Sign in with your Plex account. The claim token links the server to that account
on the first start.
