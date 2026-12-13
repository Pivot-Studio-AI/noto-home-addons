# Noto Home Bridge for Home Assistant Container and Core

Run the Noto Home Bridge alongside Home Assistant Container or Core. It uses the same published image as the Home Assistant add-on and registers with Noto as a Docker installation.

## Prerequisites

- A running Home Assistant installation, a Noto account, and a Docker host. For Home Assistant Core, Docker can run on any host that can reach Core. Install the Docker Compose plugin if you plan to use the Compose example.
- The bridge container needs access to Home Assistant and outbound HTTPS and WebSockets to `api.asknoto.app`.
- After pairing, open the **Home** tab in Noto and choose which Home Assistant devices Ava can use. Until the bridge receives a device selection, it uses Home Assistant’s **Expose** settings. Noto asks for confirmation before acting on locks, alarm panels, valves, sirens, and garage, gate, or door covers.

The multi-architecture image is `ghcr.io/pivot-studio-ai/noto-home-bridge:1.2.1`. It supports x86-64 (`linux/amd64`) and ARM64 (`linux/arm64`). The corresponding per-architecture images are `ghcr.io/pivot-studio-ai/noto-home-bridge-amd64:1.2.1` and `ghcr.io/pivot-studio-ai/noto-home-bridge-aarch64:1.2.1`.

## Choose the Home Assistant URL

Use the base URL that is reachable **from the bridge container**, including the scheme and any non-default port. Replace the example hostnames with your own.

| Where Home Assistant runs | `HA_URL` and Docker networking |
| --- | --- |
| On the same host, reachable on its LAN interface | Use the host’s LAN address and the Home Assistant port, for example `http://docker-host.example:8123`. For HA Container, use its published host port if it uses Docker port mapping. |
| On the same Linux host, reachable on host loopback | Use `http://127.0.0.1:8123` and add `network_mode: host` to the `ava-bridge` Compose service or `--network host` to `docker run`. The bridge shares the host network, so host port 8124 must be free on loopback. |
| On another host | Use its reachable hostname or LAN address and port, for example `http://ha-host.example:8123`, or its HTTPS base URL if it uses TLS. |
| As a service on a shared Docker network | Use its Compose service name and container port, for example `http://homeassistant:8123`. Put both services in the same Compose project or attach the bridge to HA’s existing Docker network. |

With Docker’s default networking, `127.0.0.1` inside the bridge refers to the bridge container. To join an existing Compose network from a separate project, add `networks: [ha]` under the `ava-bridge` service and this top-level entry, replacing `homeassistant_default` with the actual network name. With `docker run`, use `--network homeassistant_default` instead.

```yaml
networks:
  ha:
    external: true
    name: homeassistant_default
```

## Create the token and pair

1. In Home Assistant, open your profile, select **Security**, and create a **Long-lived access token**. Copy it for the next step.
2. Save [docker-compose.example.yml](docker-compose.example.yml) in a private directory if you are using Compose. In that directory (or your working directory for `docker run`), create a private `.env` file before adding the token.

   ```sh
   (umask 077; touch .env)
   chmod 600 .env
   ```

3. Edit `.env` and replace the placeholders. Keep this file private and out of version control.

   ```dotenv
   HA_URL=<Home Assistant base URL>
   HA_TOKEN=<long-lived access token>
   ```

4. Choose one of the following launch methods.

### Docker Compose

Run these commands from the directory containing the Compose file and `.env`.

```sh
docker compose -f docker-compose.example.yml up -d
docker compose -f docker-compose.example.yml logs -f ava-bridge
```

### Docker CLI

Run these commands from the directory containing `.env`. Add the network option from the URL section if needed.

```sh
docker run -d --name ava-bridge \
  --restart unless-stopped \
  --env-file .env \
  -e AVA_CONNECT_PORT=8099 -e AVA_CONNECT_BIND=0.0.0.0 \
  -p 127.0.0.1:8099:8099 \
  --mount type=volume,source=ava-bridge-state,target=/data \
  --health-cmd "python -c \"from urllib.request import urlopen; urlopen('http://127.0.0.1:8124/healthz', timeout=3).close()\"" \
  --health-interval 30s --health-timeout 5s --health-retries 3 --health-start-period 15s \
  ghcr.io/pivot-studio-ai/noto-home-bridge:1.2.1
docker logs -f ava-bridge
```

Both methods keep the bridge credential in a named volume mounted at `/data`. Use the same Compose directory and project name for subsequent commands so Compose reuses its project-scoped volume.

## Connect to Noto

Open <http://localhost:8099> on the Docker host. Select **Connect to Noto**, use **Open Noto**, and enter the code shown on the bridge page. The corresponding menu is **Noto → Home tab → Connect Home Assistant → Docker or Core**. Approve the request only if you started it here. The page changes to **Connected to Noto** and the bridge connects without a restart.

The page is off when `AVA_CONNECT_PORT` is unset. `AVA_CONNECT_BIND` defaults to `127.0.0.1`. The Compose and Docker CLI examples listen on all container interfaces and publish the page only on the host’s loopback.

- **Host networking:** With `network_mode: host` (or `--network host`), remove the port mapping and drop `AVA_CONNECT_BIND` so the page stays on host loopback. Keep `AVA_CONNECT_PORT=8099`.
- **Headless Docker host:** On your computer run `ssh -L 8099:127.0.0.1:8099 user@docker-host`, then open <http://localhost:8099>.
- **Opt-in LAN access:** Keep `AVA_CONNECT_BIND=0.0.0.0`, publish `8099:8099`, and open port 8099 using the Docker host’s LAN IP address. Anyone who can open the page could approve this bridge into their own Noto household.

Look for `Paired with Noto` followed by `[ava-bridge household] connected to Noto.` in the logs. The Docker health check probes the bridge’s separate loopback health listener.

### Pairing code fallback

If the page is unavailable, request a pairing code under **Noto → Home tab → Connect Home Assistant → Docker or Core**. Set `AVA_PAIRING_CODE` in `.env` and recreate the container. Codes last ten minutes and work once. Remove `AVA_PAIRING_CODE` after pairing and recreate the container again with the same volume.

With Compose, apply an edited `.env` with `docker compose -f docker-compose.example.yml up -d --force-recreate`. With the Docker CLI, run `docker rm -f ava-bridge` and repeat the original `docker run` with the same named volume.

## Update

Change the pinned tag to the desired published version, then pull and start that version.

```sh
docker compose -f docker-compose.example.yml pull
docker compose -f docker-compose.example.yml up -d
```

With the Docker CLI, `docker pull` the new image tag, run `docker rm -f ava-bridge`, then repeat the `docker run` command with the new tag. Keep the existing named volume mounted at `/data` for either method. Avoid `docker compose down -v` and deleting the volume, which would remove the saved credential.

## Disconnect or re-pair

Revoke the bridge in Noto’s Home settings. When the bridge receives the revocation, it clears its saved credential and logs `Noto revoked this bridge. Disconnected from Noto. Re-pair …`. If you are retiring the installation, stop the container and revoke its long-lived access token in Home Assistant.

To reconnect, open the **Connect to Noto** page and start a new request. Re-pairing issues a new credential.

## Troubleshooting

Pairing messages have the prefix `[ava-bridge pairing]` after the timestamp. The pairing code is never logged. Use the Compose or Docker CLI log command above.

| Log message after the prefix (starts with) | What to do |
| --- | --- |
| Waiting for pairing. | Open the **Connect to Noto** page. |
| Waiting for approval in Noto. | Enter the code shown on the page in Noto and approve the request. |
| Pairing request expired. / Pairing request was denied in Noto. | Select **Try again** on the page. |
| Noto is rate limiting pairing. | Follow the page message. If the request has not started yet, wait for **Try again**. |
| Waiting for a pairing code. | Request a code in Noto, set `AVA_PAIRING_CODE` in `.env`, and recreate the container. |
| Pairing with Noto using the configured pairing code. | Pairing is in progress. Wait for the next message. |
| Paired with Noto | If you used the fallback, clear the code after the bridge logs `connected to Noto.` |
| Pairing failed: could not read the Home Assistant version. Retrying in 10s. | Check `HA_URL`, the Docker network, and whether `HA_TOKEN` is valid for this Home Assistant instance. The bridge retries automatically. |
| Pairing failed: Pairing code is invalid, expired or already used. | Request a fresh code, update `.env`, and recreate the container. |
| Pairing failed: Noto rejected the pairing request. | Check the code format and copy the full fresh code into `.env`, then recreate the container. |
| Pairing failed: Noto did not accept the pairing request. | Check that the container can reach `https://api.asknoto.app`, then try a fresh code and recreate the container. |
| Pairing failed: Could not exchange or save the pairing credential. | Check that the container can reach Noto and write to `/data` and that the volume has free space. Then try a fresh code and recreate the container. |
| Pairing failed: … Retrying in …s. | Read the reason in the same line. Rate limiting and temporary Noto outages retry automatically. |
| Already paired; the configured pairing code is not used. | The saved credential is in use. Clear the code from `.env` and recreate the container. |
| Noto revoked this bridge. | Follow the re-pairing steps above if you want to reconnect. |

If the bridge pairs but never logs `connected to Noto.`, check outbound HTTPS and WebSocket access from the container. If it connects but devices are missing, check the selected devices in Noto’s **Home** tab.
