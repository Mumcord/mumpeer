<div align="center">

<img src="assets/mumpeer-banner.svg" alt="mumpeer: the relay for Mumcord's peer-to-peer features" width="560">

**Screen sharing and full-size images between Mumcord users, even when NAT, CGNAT or a firewall is in the way, and without showing anyone's IP address to the other person.**

[![CI](https://img.shields.io/github/actions/workflow/status/Mumcord/mumpeer/ci.yml?branch=main&label=CI&logo=github)](https://github.com/Mumcord/mumpeer/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Mumcord/mumpeer?include_prereleases&sort=semver&logo=github)](https://github.com/Mumcord/mumpeer/releases)
[![Licence](https://img.shields.io/github/license/Mumcord/mumpeer)](LICENSE)
[![Docker image](https://img.shields.io/badge/docker-ghcr.io%2Fmumcord%2Fmumpeer-2496ED?logo=docker&logoColor=white)](https://github.com/Mumcord/mumpeer/pkgs/container/mumpeer)
<br>
[![Rust 1.90+](https://img.shields.io/badge/rust-1.90%2B-b7410e?logo=rust)](Cargo.toml)
[![Platforms](https://img.shields.io/badge/platforms-Linux%20x86__64%20%7C%20aarch64-555)](#releases)

[Quick start](#quick-start) · [Docs](docs/README.md) · [Configuration](docs/configuration.md) · [Operator guide](docs/operator-guide.md) · [FAQ](docs/faq.md)

</div>

## What is mumpeer?

[Mumcord](https://github.com/Mumcord/mumcord) is a modern client for Mumble voice chat. Voice
and text go through the Mumble server as always, but bigger things such as **screen sharing**,
**full-size images** and **older chat history** travel directly between two Mumcord users (peer to peer). That saves
the server's bandwidth, but a direct connection does not always work:

- **NAT and carrier-grade NAT (CGNAT):** many home and mobile connections share one public
  address with other customers, so nobody can reach them from outside.
- **Strict firewalls:** office, school and hotel networks often block UDP or everything except
  web ports.
- **Privacy:** a direct connection shows each person's IP address to the other. Some users do
  not want that.

mumpeer is the answer: a small relay server that a community runs next to its Mumble server.
When the direct way fails, or a user chooses to hide their IP address, both Mumcord clients
connect to the relay instead, and it passes their **end-to-end encrypted** packets to each
other, much like a TURN server does for video calls. The relay cannot read or change what it
forwards.

## How it fits together

None of the pieces touches the Mumble server:

| Piece | Role |
| --- | --- |
| **Mumble server** (murmur / mumble-server) | Unmodified. Carries voice, chat and the small signalling messages between clients and the bot. |
| **[mumbot](https://github.com/Mumcord/mumbot) `peer`** | A bot user on the Mumble server. Tells Mumcord clients that the relay exists (address, ports, certificate fingerprint) and asks mumpeer for a short-lived token for each pair of users. |
| **mumpeer** (this repo) | The relay. Accepts only pairs the bot created and forwards packets between exactly those two clients (or, for a broadcast, from the sharer to its viewers). |
| **[Mumcord](https://github.com/Mumcord/mumcord)** | The client. Tries a direct connection first (unless the user hides their IP), then falls back to the relay. |

Mumcord works fully without bot and relay; they only add a fallback.

```mermaid
flowchart LR
    subgraph community["Community host"]
        M["Mumble server<br/>(unmodified)"]
        B["mumbot peer"]
        R["mumpeer<br/>UDP + TCP 443"]
        B -- "allowlist API<br/>127.0.0.1:7480" --> R
    end
    A["Mumcord client A"]
    Z["Mumcord client B"]
    A <-- "voice, chat,<br/>signalling" --> M
    Z <-- "voice, chat,<br/>signalling" --> M
    B <-- "announcement,<br/>tokens" --> M
    A == "QUIC/UDP or TLS/TCP<br/>outer link (mTLS)" ==> R
    Z == "QUIC/UDP or TLS/TCP<br/>outer link (mTLS)" ==> R
    A -. "inner QUIC session, end-to-end encrypted" .- Z
```

1. The bot polls the relay's status and announces it to every Mumcord client that joins.
2. When two users need the relay, one client asks the bot for a token. The bot calls
   `POST /v1/pairs` with both users' certificate hashes and sends the token to both.
3. Both clients connect to the relay with their own Mumble certificate and send the token.
4. The relay answers `ready` to both and from then on copies their packets to each other
   unchanged.

Details: [wire and handshake overview](docs/protocol.md). Broadcasts work the same way, with
one sharer and several viewers instead of a pair; see the
[bot API](docs/api.md#broadcasts).

## Features

- **Two transports:** QUIC over UDP for speed, TLS over TCP for networks that block UDP. Both
  default to port 443, which almost every network allows. One side may use UDP while the other
  uses TCP.
- **Not an open proxy:** the relay only forwards between the two sides of one pair the bot
  created, or from the sharer of a broadcast to the viewers the bot admitted. It never opens a
  connection itself.
- **Broadcasts:** one user shares their screen with up to 25 viewers (`max_viewers_per_broadcast`)
  while uploading it only once; the relay makes the copies. Needs `screen_share` allowed and
  `max_broadcasts` above 0. The relay forwards the sharer's video and audio to the admitted
  viewers without being able to read it. Camera sharing uses the same broadcasts (`camera`
  allowed, up to `max_camera_broadcasts` cameras, each capped at `camera_max_kbps`). See the
  [wiki](https://github.com/Mumcord/mumpeer/wiki/Configuration#broadcasts).
- **Media profile (0.3.0):** for publishers that ask for it (`media` in `POST /v1/broadcasts`),
  the relay routes the media link by the channels the profile declares, reassembles media
  messages into per-viewer queues, and keeps the latest stream description of a broadcast so
  viewers who join late receive it. When broadcasts are available, `GET /v1/status` advertises
  the profile as `media`. The relay still cannot read the payloads.
- **Plugin data:** Mumcord plugins can exchange data through the relay (pairs and broadcasts
  with `use = plugin_data`). It is **on by default**: set `[uses] plugin_data = false` to turn it off.
  `[plugin_data]` limits it: `max_kbps_per_sender` (512, announced to clients), `max_broadcasts`
  (16), `max_share_percent` (25 % of `total_mbit`) and `max_unit_bytes` (65536). Plugin data has
  the lowest priority and only uses bandwidth the other uses leave free. See the
  [wiki](https://github.com/Mumcord/mumpeer/wiki/Configuration#allowed-uses).
- **Chat history:** Mumcord clients load older chat messages from each other and from a
  history bot (`mumbot` with the `history` module) through the relay (`use = history`, `hist` in
  Mumcord). It is on by default; `[history] session_mbit` (20) limits each history session, and a
  history session counts against `max_sessions_per_peer` of the person who asked only, so one bot
  can serve many people at once.
- **Allowed uses:** the `[uses]` switches (`images`, `files`, `screen_share`, `camera`, `plugin_data` and `history`, all on by default) let the operator
  decide which kinds of traffic the relay carries; Mumcord shows disabled uses with a reason.
- **Strong identity checks:** TLS 1.3 only, a client certificate is mandatory, and clients pin
  the relay's certificate by its SHA-256 fingerprint.
- **Short-lived pair tokens:** 256-bit random, valid for 120 seconds by default, usable once
  per side, and bound to the two certificates they were made for.
- **Limits built in:** bandwidth per session and in total, session counts overall and per
  user, new connections and failed handshakes per source address, pairs per minute.
- **Zero setup for identity:** the relay generates its key and self-signed certificate on
  first start and prints the fingerprint; the bot announces it.
- **Small and quiet:** one static Linux binary or a small Docker image, running as a non-root
  user, with minimal logs and nothing about users written to disk.

## Security and privacy

- **End-to-end encryption:** what travels through the relay is an inner QUIC connection
  between the two Mumcord clients, encrypted end to end and pinned to their Mumble
  certificates. A relay that forwarded to the wrong person could not even complete that inner
  handshake.
- **Mutual TLS on the outer link:** every client proves it owns its Mumble certificate; the
  relay identifies it by the certificate hash, the same one the Mumble server uses.
- **Pair tokens:** only the two certificates named in a pair can use its token, each side
  once, within the token lifetime. The relay keeps only a SHA-256 hash of each token.
- **API secret:** at least 32 characters, read from the environment or a file (never from the
  config), compared in constant time, never logged. The API listens on loopback by default.
- **Minimal logs:** no full IP addresses, no full certificate hashes, no tokens, no secret,
  no packet contents. See [what is logged](docs/operator-guide.md#logs).

**What the operator can see.** A relay must know where to send packets, so the person running
it can see the IP addresses of both users in a session, which two certificate hashes talk to
each other, and how much data flows and when. They cannot see the contents. Mumcord tells
users this before they use a relay. Pairs, sessions and counters live in memory only; the only
files the relay writes are its own key and certificate.

To report a vulnerability, follow the [security policy](SECURITY.md); fixes are made for the
latest release. More: [Security & privacy](docs/wiki/Security-and-privacy.md). Operator guides for every topic are
in the [wiki](https://github.com/Mumcord/mumpeer/wiki).

## Quick start

The fastest way to try mumpeer is the ready-made example in mumbot, which starts a standard
Mumble server, mumpeer and the peer bot side by side:
**[mumbot `examples/peer-with-relay`](https://github.com/Mumcord/mumbot/tree/main/examples/peer-with-relay)**.

### Docker

```sh
mkdir mumpeer && cd mumpeer
# The API secret the bot uses: at least 32 random characters, never in a config file.
openssl rand -hex 32 > api_secret
curl -fsSL -o mumpeer.toml https://raw.githubusercontent.com/Mumcord/mumpeer/main/mumpeer.example.toml
# Set public_host to the DNS name or IP address clients connect to, e.g. relay.example.org.
"${EDITOR:-nano}" mumpeer.toml
# The container runs as uid 10001; only that user may read the secret.
sudo chown 10001 api_secret && sudo chmod 400 api_secret

docker run -d --name mumpeer --restart unless-stopped \
  -p 443:443/udp -p 443:443/tcp \
  -v "$PWD/mumpeer.toml:/config/mumpeer.toml:ro" \
  -v "$PWD/api_secret:/run/secrets/mumpeer_api_secret:ro" \
  -v mumpeer-data:/var/lib/mumpeer \
  ghcr.io/mumcord/mumpeer:0.3.2

docker logs mumpeer 2>&1 | grep fingerprint
# relay fingerprint (SHA-256): 3f…a9
```

Keep the `mumpeer-data` volume: it holds the relay key, and a new key means a new fingerprint,
which clients treat as "the relay changed" until each user trusts it again.

### Docker Compose with mumbot

The bot reaches the API on `127.0.0.1:7480`, so it shares the relay's network namespace and
the API never leaves the pair:

```yaml
services:
  mumpeer:
    image: ghcr.io/mumcord/mumpeer:0.3.2
    restart: unless-stopped
    environment:
      MUMPEER_API_SECRET: ${PEER_API_SECRET:?set PEER_API_SECRET in .env}
    ports: ["443:443/udp", "443:443/tcp"]
    volumes:
      - ./mumpeer.toml:/config/mumpeer.toml:ro
      - mumpeer-data:/var/lib/mumpeer

  mumbot:
    image: ghcr.io/mumcord/mumbot:0.6.1
    command: ["peer"]
    restart: unless-stopped
    network_mode: "service:mumpeer"
    environment:
      MUMBOT_CONFIG: /config/bot.toml
      MUMBOT_PEER_API_SECRET: ${PEER_API_SECRET:?set PEER_API_SECRET in .env}
    volumes:
      - ./bot.toml:/config/bot.toml:ro   # [peer] api_url = "http://127.0.0.1:7480"
      - mumbot-data:/data

volumes:
  mumpeer-data:
  mumbot-data:
```

`MUMPEER_API_SECRET` takes precedence over `api_secret_file`. The bot's own settings (Mumble
server address, server certificate pin, registration) are in
[mumbot's peer documentation](https://github.com/Mumcord/mumbot/blob/main/docs/peer.md); the
complete, tested version of this setup is the
[peer-with-relay example](https://github.com/Mumcord/mumbot/tree/main/examples/peer-with-relay).

### Binary

Download `mumpeer-<version>-linux-x86_64.tar.gz` or `…-linux-aarch64.tar.gz` from the
[releases](https://github.com/Mumcord/mumpeer/releases), check it against `SHA256SUMS`, and
run `mumpeer --config /etc/mumpeer/mumpeer.toml` (or set `MUMPEER_CONFIG`). A systemd unit is
in the [operator guide](docs/operator-guide.md#run-as-a-systemd-service).

## Configuration

One TOML file; only `public_host` is required. Full reference:
[docs/configuration.md](docs/configuration.md). Example:
[`mumpeer.example.toml`](mumpeer.example.toml).

| Key | Default | Meaning |
| --- | --- | --- |
| `public_host` | (required) | DNS name or IP address announced to clients |
| `udp_listen` / `tcp_listen` | `[::]:443` | Relay listeners (QUIC / TLS) |
| `api_listen` | `127.0.0.1:7480` | Allowlist API for the bot |
| `data_dir` | `/var/lib/mumpeer` | Generated relay key and certificate |
| `[uses]` | all `true` | Which uses the relay carries: `images`, `files`, `screen_share`, `camera`, `plugin_data`, `history` |
| `[history]` | `session_mbit = 20` | Bandwidth per chat-history session and direction (only with `[uses] history`) |
| `api_secret_file` | none | File with the API secret (or `MUMPEER_API_SECRET`) |
| `cert_file` / `key_file` | none | Your own certificate and key instead of the generated one |
| `[limits]` | see below | Bandwidth, session and rate limits |

Environment: `MUMPEER_CONFIG` (config path, default `/etc/mumpeer/mumpeer.toml`; the Docker
image sets `/config/mumpeer.toml`), `MUMPEER_API_SECRET`, `RUST_LOG` (default `info`).

## Ports and firewall

| Port | Protocol | Who connects | Open to the internet? |
| --- | --- | --- | --- |
| 443 (`udp_listen`) | UDP (QUIC) | Mumcord clients | **Yes** |
| 443 (`tcp_listen`) | TCP (TLS) | Mumcord clients whose network blocks UDP | **Yes** |
| 7480 (`api_listen`) | TCP (HTTP) | mumbot `peer` only | **No**, keep it on loopback |

- The relay announces the ports it **listens** on. With Docker, publish each port under the
  same number on the host (`443:443`), or clients are sent to the wrong port.
- Already running a web server on TCP 443? mumpeer's TLS needs client certificates and cannot
  be terminated by a reverse proxy. Use another port, or pass the connection through by ALPN;
  see [port 443 and reverse proxies](docs/operator-guide.md#port-443-and-reverse-proxies).
- Some networks filter or throttle UDP 443. The TCP fallback covers that, at a little more
  latency.

## Limits

Defaults are sized for a 2-vCPU VPS with about 50 parallel screen shares:

| Key | Default | Meaning |
| --- | --- | --- |
| `session_mbit` | 10 | Bandwidth per session and direction; above it packets are dropped |
| `total_mbit` | 200 | Bandwidth of all sessions together |
| `max_sessions` | 50 | Sessions at the same time (`relay_full` above) |
| `max_sessions_per_peer` | 4 | Sessions per client certificate (`peer_limit` above); history sessions count for the asker only |
| `token_ttl_s` | 120 | Time for both sides to connect with a new token |
| `idle_timeout_s` | 60 | A session without packets ends after this time |
| `max_session_s` | 0 | Maximum session length, 0 = unlimited |
| `conn_per_ip_per_min` | 20 | New connections per source address and minute |
| `failed_per_ip_per_min` | 10 | Failed handshakes or API logins per source address and minute; then blocked for 10 minutes |
| `pairs_per_min` | 120 | Pairs the bot may create per minute |
| `max_broadcasts` | 4 | Screen-share broadcasts at the same time, 0 = off |
| `max_camera_broadcasts` | 18 | Camera broadcasts at the same time, 0 = off |
| `max_viewers_per_broadcast` | 25 | Viewers per broadcast (screen shares and cameras) |
| `broadcast_in_mbit` | 15 | Sharer upload per broadcast |
| `broadcast_out_mbit` | 300 | All copies of one broadcast; also counts against `total_mbit` |
| `camera_max_kbps` | 2500 | Sender upload per camera broadcast |

IPv6 sources are counted per /64. When the bot has not called the API for 90 seconds, new
connections are refused with `bot_gone`, and running sessions end after 60 seconds without
traffic.

## Upgrading

- **Docker:** pull the new tag and recreate the container. Keep the `mumpeer-data` volume, so
  the fingerprint stays the same.
- **Binary:** replace the file and restart the service.
- Running relay sessions end on restart; Mumcord sets up a new one when needed. The bot sees
  the new `boot_id` and announces the relay again.
- The config rejects unknown keys, so read [`CHANGELOG.md`](CHANGELOG.md) before upgrading.
- **Chat history (next release):** the `history` use is on by default after the upgrade and
  appears in `uses` of `GET /v1/status`. Set `[uses] history = false` to keep it off. A history
  bot needs relay tokens from the peer bot like every user (with mumbot's default
  `registered_only`, it must be registered on the Mumble server).

## Releases

Each version is published as static Linux binaries (x86_64 and aarch64) with `SHA256SUMS` on
the [releases page](https://github.com/Mumcord/mumpeer/releases), and as a multi-arch Docker
image:

```sh
docker pull ghcr.io/mumcord/mumpeer:0.3.2
```

`latest` follows the newest stable version; pre-releases (`-rc.N`) never move it. Pin a version
in production.

### SBOM

Every release has a software bill of materials (SBOM) as CycloneDX 1.5 JSON for each file whose
contents differ, attached to the release and listed in `SHA256SUMS`:

- `mumpeer-<version>-linux-x86_64.cdx.json` and `…-linux-aarch64.cdx.json` for the binaries: the
  Rust crates compiled for that target (without build and test dependencies) and what is linked
  in statically: the Rust standard library, musl libc and the runtime of the Zig toolchain, with
  the versions of the builder image. The C code of `aws-lc-sys`, `ring` and `bovnar` is built from those crates
  and is covered by their entries.
- `mumpeer-<version>-docker-amd64.cdx.json` and `…-docker-arm64.cdx.json` for the Docker image:
  the same as the binary of that platform, plus the Alpine packages of the image.

To make them locally, install the cargo-cyclonedx version from `scripts/tools.env`
(`cargo install cargo-cyclonedx --version <version> --locked`) and run
`scripts/generate-sbom.sh 0.0.0 out` (needs Docker and jq). A third argument adds the image, for
example `ARCHS=x86_64 scripts/generate-sbom.sh 0.0.0 out mumpeer:dev`.

## Development and contributing

```sh
cargo fmt --all --check
cargo clippy --all-targets -- -D warnings
cargo test                      # includes end-to-end relay tests on loopback
docker build -t mumpeer:dev .
```

[`testenv/`](testenv/README.md) starts a local Mumble server, the relay bot and mumpeer, plus
network namespaces that block direct connections or UDP. Never test against public servers or
relays.

Contributions are welcome; see [`CONTRIBUTING.md`](CONTRIBUTING.md). Keep changes small and focused, with tests for new logic, and use
[Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `docs:` …).
User-visible changes get a line in [`CHANGELOG.md`](CHANGELOG.md). The behaviour follows the
relay specification in Mumcord (`specs/04-mumpeer-relay-specification.md`); open an issue
before larger changes.

### Releasing

Maintainers only. A release is built by pushing a version tag; publishing stays a manual step.

1. Set the new version in `Cargo.toml`, run `cargo check` so `Cargo.lock` follows, and move the
   `[Unreleased]` entries in `CHANGELOG.md` under the new version. Merge this to `main`.
2. Tag the merge commit and push the tag: `git tag v<version> && git push origin v<version>`.
3. The `Release` workflow checks that the tag matches the Cargo version and points to a commit
   on `main`, builds static Linux binaries (x86_64 and aarch64), and pushes the multi-arch image
   to `ghcr.io/mumcord/mumpeer` with the version tag. Plain versions also move `latest`;
   pre-release tags such as `v<version>-rc.1` do not.
4. The workflow writes the SBOMs (see [SBOM](#sbom)) from the tagged commit and the pushed image.
5. The workflow creates a **draft** GitHub release with the binaries, the SBOMs and `SHA256SUMS`.
   Review it and publish it by hand.

## Licence

GNU Affero General Public License v3.0, see [`LICENSE`](LICENSE).

## Related projects

- **[Mumcord](https://github.com/Mumcord/mumcord):** the modern Mumble client that uses the relay.
- **[mumbot](https://github.com/Mumcord/mumbot):** headless bots for any Mumble server, including
  the `peer` bot that announces mumpeer.
