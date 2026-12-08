# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.4] - 2026-12-08

### Changed

- Cover: the official logo of PG LAB Electronics (with its trademark notice)

## [0.1.3] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.2] - 2026-10-25

### Fixed

- A message over 8 KB whose header arrived in the same TCP chunk as the
  CONNACK made the guard drop the whole chunk: the CONNACK never reached the
  client, the attempt was counted as "closed without answering" and, at the
  second time, the module stopped for good as if the credentials had been
  refused. The packets that precede the refused one are now delivered before
  the cut, so such a message only cuts the connection (tried again).

## [0.1.1] - 2026-10-24

### Added

- PG LAB Electronics E-Boards over an MQTT broker of the local network (the
  user's own, or the one of Gladys): the boards announce themselves
  (`pglab/discovery`), each relay, each shutter and the board itself become
  devices.
- Relays: a switch only when declared safe (`board-id:number`, or a plain
  number with a single board); otherwise a read-only state with "Turn on" /
  "Turn off" buttons behind an option off by default.
- Shutters: open, close and stop, never a switch.
- Board temperature and processor voltage, throttled (60 s by default).
- The layout and MAC address of each board are kept as first announced; a
  changed one is not applied without a Scan, and meanwhile its relays and
  the opening of its shutters are refused (stop and close are not). Two
  boards with the same name: states ignored, every command but a stop
  refused.
- Credentials refused by the broker: a final stop kept in `/data` (no
  secret there), lifted by other credentials or the test button after a
  successful connection.
- MQTT 5 with packets bounded to 8 KB, and a guard on the raw socket that
  cuts a larger packet before reading it; MQTT 3.1.1 with a broker without
  MQTT 5 (said in the status). TCP and TLS only.
- Stop and close of a shutter routed from the accepted configuration (kept
  in `/data` with the name and the type), without waiting for an
  announcement; also with two boards of the same name. Another name or
  type is applied only by a Scan.
- A Scan forgets the boards seen in passing; a repeated discovery never
  delays the devices; the status counters are posted at most every 10 s.
- A CONNECT carrying credentials closed or unanswered twice in a row (once
  the TCP or verified TLS connection is open) stops for good, like refused
  credentials; a password without a user name is a
  configuration problem.
- One MQTT session (the test button uses it), 300 states per minute at
  most, transport badges (a board silent for 5 minutes is unreachable),
  messages in French or English.

[Unreleased]: https://github.com/LM1LC3N7/gladys-pglab/compare/v0.1.4...HEAD
[0.1.4]: https://github.com/LM1LC3N7/gladys-pglab/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/LM1LC3N7/gladys-pglab/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-pglab/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-pglab/releases/tag/v0.1.1
