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
