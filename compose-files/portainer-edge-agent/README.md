# Portainer Edge Agent

Connects this Docker host to a Portainer server as an Edge environment.

- **Upstream project**: [Portainer Agent](https://github.com/portainer/agent)
- **Documentation**:
  [Portainer Edge Agent on homelab-alpha.nl](https://homelab-alpha.nl/docker/compose-info/portainer-edge-agent/)

## Quick Start

> [!NOTE]
>
> Requires Docker Compose 2.24.0 or later.

1. In Portainer, add an Edge Agent environment and copy its Edge ID and Edge key
   to `PORTAINER_AGENT_ID` and `PORTAINER_AGENT_KEY` in `.env` (Docker Compose
   CLI) or `stack.env` (Portainer).

2. The agent checks the TLS certificate of the Portainer server
   (`EDGE_INSECURE_POLL=0`). If your server still uses the self-signed
   certificate of Portainer, give it a trusted certificate, or set
   `EDGE_INSECURE_POLL=1` in `.env` or `stack.env` at your own risk.

3. Start the stack:

   ```bash
   docker compose up -d
   ```

## Default Access

The Edge Agent has no web interface. It connects to your Portainer server, where
the environment shows up once the agent is running.

> [!NOTE]
>
> The file system of the host is not mounted in the agent, so the host
> management features of Portainer, such as browsing the host files, do not
> work. If you need them, add `/:/host:ro` to `volumes` in `compose.yml`. The
> agent can then read every file on the host directly, including passwords and
> keys.

## Default Login Credentials

The agent has no login. It authenticates with `PORTAINER_AGENT_ID` and
`PORTAINER_AGENT_KEY` from the `.env` or `stack.env` file.
