# mkwmp-pterodactyl

Pterodactyl Panel egg (`PTDL_v2`) for hosting an [InfinityMP/mkwmp](https://github.com/InfinityMP/mkwmp) dedicated server.

## Container Requirement

No custom Docker image is required. Upstream `InfinityMP/mkwmp` releases ship a precompiled Linux `server` binary (`mkwmp-server-<version>.zip`), which runs directly on the official Pterodactyl Debian image (`ghcr.io/pterodactyl/yolks:debian`).

## Installation

1. Download `egg-mkwmp.json` from the [`nightly` release](../../releases/tag/nightly) (or directly from this repository).
2. In your Pterodactyl Admin Panel, go to **Nests** → **Import Egg** and upload `egg-mkwmp.json`.
3. Create a server using the **MKWMP Server** egg and configure the variables:
   - **MKWMP Version**: `latest` (default) or a specific release tag such as `v1.9.1`.
   - **Public IPv4 Address**: Your server's public IPv4 address (leave blank to fall back to the Pterodactyl allocation IP).
   - **Server Name**: Display name in the MKWMP server browser (max 32 characters).
   - **Player Capacity**: Maximum simultaneous seated players (default `50`).
   - **TURN Relay Port**: UDP port for the TURN relay (default `3478`).

## Required Ports

Ensure the following ports are allocated/forwarded to the server:

| Protocol | Port(s) | Purpose |
| --- | --- | --- |
| TCP | `7000` (or `SERVER_PORT`) | Seat API (mod sign-in & tickets) |
| TCP | `8905` | Game online services (NPLN TLS) |
| TCP | `8906` | Gamesync match data |
| UDP | `3478` (or `TURN_PORT`) | TURN relay |
| UDP | `8907` | Voice chat & camera relay |
| UDP | `10025` | NAT check |
| UDP | `49152-49407` | TURN relay media sockets |

## Releasing the Nightly Egg

The [`Release Nightly Egg`](.github/workflows/release-nightly.yml) workflow is manually triggered (`workflow_dispatch`):

1. Open the **Actions** tab in GitHub and select **Release Nightly Egg**.
2. Click **Run workflow** (optionally specify a `mkwmp_version` tag, or leave as `latest`).
3. The workflow validates the upstream `InfinityMP/mkwmp` release, prepares `egg-mkwmp.json`, and publishes it to the `nightly` GitHub Release.
