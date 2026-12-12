# libp2p-rtc relay on CapRover

Uses the nightly image CI publishes (`ghcr.io/scobru/libp2p-rtc:nightly`, see
`../.github/workflows/build.yml`). If Actions never ran on this fork, push the
default branch once, or switch to `ghcr.io/free-network/libp2p-rtc:nightly`.

## Deploy

1. CapRover dashboard: **Apps -> Create New App** -> name `libp2p-rtc-relay`.
2. **Config**: image `ghcr.io/scobru/libp2p-rtc:nightly`, command from
   `docker-compose.yml` (`--is-relay --port 4001 --ws-listen 0.0.0.0:7700`).
3. **Ports** (CapRover box network settings): `4001/udp`, `4001/tcp`,
   `4443/tcp` (WSS for browsers), `7700/tcp` (WebSocket API).
4. **Persistent directories**: map container `/data` to a CapRover volume
   (identity key, ledger, relay list live there).
5. Optional flags in the command: `--external-ip YOUR.PUBLIC.IP` behind NAT,
   `--token SECRET` to lock the API. Deploy.

Or with Docker Compose directly: `docker compose -f caprover/docker-compose.yml up -d`

Check the node is reachable: its multiaddrs (including the relay address) are
written to `/data/addrs`, and the API on port 7700 answers WebSocket requests.

## Deploy from git (captain-definition)

The repo root `captain-definition` wraps the nightly image and sets the relay
CMD, so CapRover can deploy straight from this branch (App -> Deployment ->
Method 3, repo `scobru/libp2p-rtc`, branch `caprover-relay`) or with
`caprover deploy`. Set the container HTTP port to `7700`, and still do the
Ports and Persistent directories steps above (UDP 4001 cannot go through the
CapRover proxy; publish it on the host).

## Gotchas

- **Persist `/data`.** Without a volume the identity key is recreated on every
  deploy, so the relay gets a new peer ID each time. Log line to look for:
  `created a new identity` (should appear only on the first start).
- **`--external-ip`** (set in `captain-definition` / the compose file) must be
  the server's public IP. Without it the node logs
  `not announcing: no external address yet`. With it you should see
  `public address addr=/ip4/<IP>/udp/4001/...`.
- Deploying from git rebuilds from `captain-definition`; the compose file is
  only used by `docker compose`.
