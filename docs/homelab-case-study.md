# Linux Homelab: Private Access, Automation and Media Services

I built this homelab to develop practical experience with Linux administration,
container deployment, networking and automation. The goal was to create a useful
system whose configuration and operating behavior I could understand, inspect
and document.

The lab brings together a Linux host, containerized media services, a Discord
assistant, an Android TV dashboard and a separately managed Raspberry Pi. My work
combines integration of established services with supporting Python tools,
configuration, diagnostic helpers and operational documentation.

## Architecture

![Detailed logical homelab architecture with square-cornered components](images/homelab-architecture.png)

[Full-size image](images/homelab-architecture.png) ·
[Editable vector diagram](images/homelab-architecture.svg) ·
[Media workflow detail](images/architecture.png)

The diagram uses generic device labels and shows logical service relationships.
It separates private connectivity, Discord traffic, the download VPN path and
host-side storage operations. Application state and media payloads have distinct
roles and access requirements.

## Platform and components

| Component | Role in the lab |
| --- | --- |
| Linux laptop host | Main service and management platform; Intel Core i7-7700HQ, approximately 16 GB RAM and a data filesystem of approximately 920 GiB. |
| Docker and Compose | Service configuration, container lifecycle and explicit filesystem/network relationships. |
| Jellyfin | Playback and library indexing with persistent configuration/cache and read-only media binds. |
| Gluetun and WireGuard | Separate network path for the download client, with a privately stored tunnel profile. |
| qBittorrent | Non-root download client sharing the gateway's network namespace and writing to staging. |
| Tailscale and OpenSSH | Private connectivity and explicit remote management of the Raspberry Pi. |
| Jarvis | Discord-based automation, persistent request context, reminders and operational reporting. |
| TV Live Dashboard | Native Android TV launcher, local interface and selected information from a Python backend. |
| Inspection tools | File-type checks, media probing, piece-hash verification and interpretation of scan coverage. |

The capacity figures describe the main host reviewed on November 29, 2026.
Service identities, network addresses, keys and private application data are
kept outside the public examples.

## Separating playback, downloads and administration

One important design decision was keeping the download tunnel independent of
the host's ordinary service and administration paths. Jellyfin and host
management do not depend on routing through the commercial VPN gateway.

The download client uses the gateway container's network namespace. Its own
container does not independently publish management ports. Its persistent
mounts provide the client configuration and download staging, while the gateway
receives the WireGuard profile through a read-only bind.

Tailscale serves a different purpose: private device connectivity. For the Pi,
ordinary OpenSSH runs over that private path with a dedicated client identity,
strict server host-key verification and an explicit target check. The helper
validates the expected hostname, account, architecture and userspace before
reporting success. The associated firewall reference filters non-Tailscale
TCP/22 traffic in both IP families.

These boundaries make the configuration easier to reason about. Changing the
download stack does not require treating it as the host's administration
gateway, and authorizing an SSH identity does not grant a new privilege level.

## Storage and controlled media intake

The data filesystem has `noexec,nosuid,nodev` set. Download staging is separate
from the movies, shows and music libraries. Jellyfin can read the selected
libraries through read-only binds; it has its own writable configuration and
cache. The download container does not receive a writable library bind.

Completion is the start of the release process. The documented workflow checks
the selected item's paths and destination conflicts, examines file types and
sidecars, reviews media streams and considers integrity and antivirus evidence
before an approved copy or move. A release is followed by destination and
Jellyfin indexing checks.

The reusable toolkit focuses on three concrete tasks:

- **Inspection:** compare supported extensions with file magic and inspect
  media streams without executing payloads.
- **Integrity:** stream exact files against supplied BitTorrent v1 piece hashes,
  including pieces spanning file boundaries.
- **Coverage:** calculate the union of reported antivirus scan windows while
  accounting for overlap, errors and unknown results.

The tools emit fixed findings and numeric item identifiers rather than raw
filenames or source paths. Inspection, integrity and scan coverage remain
separate results, each describing a specific check. The release decision stays
with the operator.

## Automation and everyday interfaces

### Jarvis Discord assistant

Jarvis connects Discord requests to a local CLI-based assistant and deterministic
commands. The project includes persistent conversations, voice transcription,
reminders, progress reporting and selected infrastructure reports. Owner and
restricted public requests follow separate execution and context rules.

Independent heartbeat and watchdog components support operational reporting.
Content-free status and telemetry are distinct from the application databases
that hold conversation or reminder state. That distinction also guides what can
be safely displayed or included in a portfolio example.

### TV Live Dashboard

The TV project is a native Android launcher with a bundled local interface and
a Python backend. It presents app shortcuts, reminders, selected status,
weather, headlines and anonymous availability. Collectors publish filtered JSON
for display, and the interface labels stale or cached data.

Local assets, remote-control navigation and app shortcuts make the TV usable as
an everyday interface. The public demo uses fictional information. Its launcher
customization and reversible package-disabling tools operate on the existing
Android firmware.

### Raspberry Pi management

The Pi management project provides an explicit remote target and a consistent
identity-check procedure. Dedicated key and host-pin files keep the connection
scoped to the intended device. The reference SSH configuration disables password
fallback, forwarding and PTY allocation for the management workflow.

The IPv4/IPv6 guard adds only its tagged rules and is paired with an SSH service
pre-start reference. The management tools remain on the Linux host; the Pi keeps
its own operating system and account permissions.

## Engineering decisions and troubleshooting

| Decision or challenge | Approach |
| --- | --- |
| GPU device permissions | Select the intended render node, map it explicitly and provide the appropriate supplemental device group. |
| Mounted storage at startup | Use systemd mount dependencies alongside Compose startup so service configuration refers to the intended data filesystem. |
| Distinct writable state | Keep databases, configuration, cache, staging and playback libraries in clearly defined roles. |
| Service status interpretation | Inspect actual container state and configured health results rather than relying only on a successful startup command. |
| Remote targeting | Keep commands inside an explicit SSH invocation and validate the target identity. |
| Repeatable diagnostics | Consolidate selected topology and mount checks into a read-only audit with a fixed report schema. |
| Recovery documentation | Document application state, rebuildable cache, media retention and configuration rollback as separate operational concerns. |
| Public portfolio material | Use generic topology labels, synthetic fixtures and filtered reports while keeping live records private. |

These choices connect individual configuration tasks to the wider system.
For example, a read-only library bind protects the playback service's view,
while staging separation controls where incoming files enter the workflow.
Mount-aware startup addresses a different concern: ensuring the expected storage
is present when services start.

## Configuration review

On November 29, 2026, the read-only audit passed all **16 selected configuration
checks**. The review confirmed the running media services, the downloader's
shared gateway namespace, the absence of independent downloader port publishing,
read-only library binds, staging separation and the data mount controls.

Jellyfin, the VPN gateway, Jarvis and the TV backend reported healthy container
status. The download client was running. The review also confirmed the active
private-access daemon and an installed antivirus scan client.

The repository's regression suite exercises containment failures and report
privacy using fabricated inputs. Reference Compose files are validated without
starting a replacement stack. [Evidence and provenance](evidence.md) records the
scope of these observations and the relationship between deployment material
and generalized portfolio examples.

## What the project demonstrates

This lab demonstrates practical Linux and container administration, filesystem
permissions, network separation, remote access, Python automation and technical
documentation. The most useful lesson has been treating a service as part of an
operating system: its startup, state, permissions, visibility and maintenance
matter as much as its initial installation.

## Related repositories

- [Jarvis Discord Assistant](https://github.com/5A-4D/jarvis-discord-bot)
- [TV Live Dashboard](https://github.com/5A-4D/tv-live-dashboard)
- [Media Intake & Security Toolkit](https://github.com/5A-4D/media-intake-security-toolkit)
- [Raspberry Pi Management over Tailscale](https://github.com/5A-4D/raspberry-pi-tailscale-management)

Configuration examples and [operations runbooks](operations.md) accompany this
case study in the media-server homelab repository.
