# Changelog

All notable changes to mumpeer are listed here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.5.1] - 2026-12-14

### Security

- Bovnar 2.2.1, the library that reads the media streams of Mumcord clients, fixes three problems
  with crafted input. The worst (GHSA-4j76-9w83-hf89, high) lets a small document with very wide
  numbers keep the processor busy for many seconds. GHSA-pfrf-mfhm-36pj (medium) is a similar
  problem when converting units, and GHSA-r7c3-97mv-9vgw (medium) can make a read from a network
  socket wait forever. The data format is unchanged. Updating is recommended for every relay.

## [0.5.0] - 2026-12-14

### Changed

- TLS and QUIC use the crypto library aws-lc-rs instead of ring. Building mumpeer from source now
  needs a C compiler and, on some targets, CMake; the release binaries and the Docker image need
  nothing new.

### Security

- Connections to the relay offer the post-quantum key exchange X25519MLKEM768 and use it with
  clients that support it (Mumcord 0.13.0 or newer). Older clients keep connecting as before.
- `serde_json` 1.0.157 fixes three problems in reading JSON (RUSTSEC-2026-0649, RUSTSEC-2026-0650,
  RUSTSEC-2026-0659). The worst of them can overflow the stack on deeply nested JSON. mumpeer reads
  messages from clients and the API into fixed structures, which that problem does not affect as
  far as we know; the fixed version is taken anyway.

## [0.4.0] - 2026-12-03

### Added

- Chat history through the relay: Mumcord clients load older messages from each other and from a
  history bot (`mumbot` with the `history` module) over a pair with `use = history` (Mumcord's
  `hist`). It is on by default and listed in `uses` of `GET /v1/status`; `[uses] history = false`
  turns it off. A history bot can be either end of such a pair, like any user.
- `[history] session_mbit` (default 20) limits each history session per direction, separately from
  `limits.session_mbit`, so a page of history arrives in a few seconds.

### Changed

- A history session counts against `max_sessions_per_peer` of the person who asked for it only, not
  of the one who holds the history, so one history bot can serve many people at once.
- The `session ended` log line names the pair's use (`pair_use`) instead of a `plugin_data` flag.
- On x86_64 hosts mumpeer now needs a processor with SSE4.2 (the x86-64-v2 level): Intel Core i
  from 2008 on, AMD from Bulldozer (2011) on. The reason is Bovnar 2.2.0, the same version
  Mumcord 0.11.0 uses; the data format is unchanged. aarch64 hosts are not affected.

## [0.3.2] - 2026-12-01

### Added

- `GET /v1/status` reports the relay's own version as `ver` (for example `"0.3.1"`), so the bot can
  pass it on and Mumcord can show which relay version a server runs.

## [0.3.1] - 2026-11-21

### Fixed

- Screen sharing through the relay works for a viewer that joins a running broadcast. The relay sent
  the cached stream description to the late joiner without the framing every other message of the
  media document has, so the viewer's client refused the whole document and no picture arrived.
- A viewer's keyframe requests on a media broadcast are rate-limited again: at most one every 2 s per
  viewer and one every 500 ms per broadcast. Before, every request reached the sharer, which encoded
  a keyframe for each of them.

## [0.3.0] - 2026-11-15

### Added

- Broadcast media profile: the relay routes new media links by the channels the profile declares,
  advertises the profile, reassembles media messages into queues, and keeps the latest description
  of a broadcast so late joiners receive it.
- Releases include a software bill of materials (SBOM, CycloneDX JSON) for each binary and each
  Docker image platform: `mumpeer-<version>-linux-<arch>.cdx.json` and
  `mumpeer-<version>-docker-<platform>.cdx.json`, listed in `SHA256SUMS`.
- Contributing guide, security policy, and issue and pull request templates.

### Changed

- The release workflow reads the builder image from the Dockerfile, so dependency bumps of the
  builder no longer break the SBOM step.

## [0.2.1] - 2026-11-08

### Changed

- **Breaking:** `[uses] plugin_data` now defaults to `true`, like every other use. Relays allow plugin
  data unless the config sets `plugin_data = false`.

## [0.2.0] - 2026-11-06

### Added

- New allowed use `camera` for Mumcord camera sharing, on by default (`[uses] camera`). The API
  accepts `use = camera` on `POST /v1/broadcasts` (`403 use_not_allowed` when it is off), and
  `GET /v1/status` lists `camera` in `uses` and reports `broadcast.max_camera`.
- Camera limits: `[limits] max_camera_broadcasts` (default 18), counted separately from the
  screen-share `max_broadcasts`, and `camera_max_kbps` (default 2500) for a camera's upload.
- New broadcast control message `want` (kind 6): a viewer's tile height, forwarded to the
  publisher with the viewer's slot in front, at most once per second per viewer.
- Test environment profile `no-camera`; the `no-broadcast` profile now turns camera broadcasts
  off too.
- New allowed use `plugin_data` for Mumcord plugin data, off by default (`[uses] plugin_data`), with
  `[plugin_data]` limits. The API accepts `use = plugin_data` for pairs and broadcasts, and
  `GET /v1/status` reports `plugin_data.max_kbps_per_sender`.
- Plugin data plane: plugin-data broadcasts carry the new `data` unit kind, and plugin data has
  the lowest priority behind every other use. The `[plugin_data]` limits are enforced: per-sender
  rate, share of the total bandwidth, unit size and a separate broadcast cap.
- Test environment profiles `plugin-data` and `no-plugin-data`; the `all` profile now turns plugin
  data on.
- README: plugin data (`[uses] plugin_data`, the `[plugin_data]` limits and the lowest priority).
- `[uses]` config section to allow or disallow images, files and screen sharing on the relay.
  `GET /v1/status` lists the allowed `uses`, and `POST /v1/pairs` takes an optional `use` and
  answers `403 use_not_allowed` for a disabled one.
- Screen-share broadcast forwarding: the sharer uploads once and the relay copies the
  end-to-end encrypted video and audio to every admitted viewer, over QUIC or TLS/TCP. Viewers
  can ask the sharer for a keyframe, and a slow viewer is reduced to a lower quality layer
  instead of disturbing the others. The broadcast ends when the sharer's link ends.
- Screen-share broadcasts API for the relay bot: `POST /v1/broadcasts`, viewer admission and
  removal, and `DELETE /v1/broadcasts/{id}`. New limits `max_broadcasts`,
  `max_viewers_per_broadcast`, `broadcast_in_mbit` and `broadcast_out_mbit`; `GET /v1/status`
  announces `broadcast.max_viewers` when broadcasts are available.
- Test environment profiles (`MUMPEER_PROFILE`: `all`, `no-files`, `no-screen`, `no-images`,
  `no-broadcast`, `old`) and `MUMPEER_IMAGE` to run a previous mumpeer release.
- Logo, README and documentation: operator guide, configuration reference, bot API reference,
  wire and handshake overview, troubleshooting, FAQ, and the pages of the GitHub wiki.

## [0.1.0] - 2026-10-31

### Added

- Relay for Mumcord peer-to-peer features: QUIC over UDP and TLS over TCP (for networks that
  block UDP), mutual TLS with the Mumble client certificate, pair-bound tokens, and unchanged
  forwarding of the end-to-end encrypted inner packets between the two sides of a pair only.
- Allowlist API for the relay bot (`/v1/status`, `/v1/pairs`, `/v1/peers/{hash}`), authenticated
  with a secret from the environment or a file.
- Self-signed relay identity generated on first start; its SHA-256 fingerprint is printed and
  announced.
- Limits: bandwidth per session and in total, maximum sessions (overall and per certificate),
  new connections and failed handshakes per source address, pairs per minute.
- Release workflow: a `v*` tag builds static Linux binaries (x86_64, aarch64) and the multi-arch
  Docker image `ghcr.io/mumcord/mumpeer`, and creates a draft GitHub release with `SHA256SUMS`.
- Minimal logging: no full IP addresses, certificate hashes, tokens or secrets.
- Docker image and a local test environment (`testenv/`) with network namespace profiles.
