# Wake-on-LAN Relay

forked from [danroc/wol-relay](https://github.com/danroc/wol-relay)

English | [简体中文](README.zh-CN.md)

Relay Wake-on-LAN (WOL) packets between multiple networks or interfaces. This is useful
for environments where devices are on separate subnets and need to be woken up remotely.

## Features

- Listens for WOL packets on specified interfaces
- Relays valid WOL packets to all other monitored networks
- Skips the source network and de-duplicates overlapping broadcast targets to avoid
  relay loops and duplicate broadcasts
- Preserves optional SecureOn passwords (4- or 6-byte suffix) when relaying
- Lightweight and easy to deploy (single binary or Docker image)
- Runs on Linux and Windows (x86_64 and ARM64)
- Multi-arch container images (linux/amd64 and linux/arm64)
- Accepts both interface names and CIDR notation for target networks

## Usage

### Docker Compose

Add the following service to your `compose.yaml` to relay WOL packets between the `eno1`
and `eno2` network interfaces:

```yaml
services:
  wol-relay:
    image: ghcr.io/wty2019wty/wol-relay:latest
    container_name: wol-relay
    network_mode: host
    command: eno1 eno2
    security_opt:
      - no-new-privileges:true
    restart: unless-stopped
```

> **Note:** `network_mode: host` is required for the container to access host network
> interfaces and broadcast packets.

Published image tags:

| Tag | Source |
| --- | --- |
| `latest` | latest `v*` release tag |
| `edge` | latest `main` branch build |
| `develop` | latest `dev` branch build |
| `0.2.12`, `0.2`, `0` | release tags |

The container listens on UDP port 9, which is a privileged port. The image therefore
runs as root by default. To run it as a non-root user, grant `CAP_NET_BIND_SERVICE`
and specify the user explicitly.

### Standalone

Prebuilt binaries for Linux and Windows (x86_64 and ARM64) are attached to each
[GitHub release](https://github.com/wty2019wty/wol-relay/releases). You can also build
and run the relay directly on your host:

```sh
# Build the binary
cargo build --release

# Run the relay
sudo ./target/release/wol-relay eno1 eno2
```

Replace `eno1` and `eno2` with the names of your network interfaces. On Windows, use
the interface aliases shown by `netsh interface` (e.g. `"Ethernet 2"`); matching is
case-insensitive. Sending broadcast packets may require elevated privileges.

### Options

The relay can also be configured with flags or environment variables (flags win):

| Flag / Argument      | Environment variable   | Default | Description                                                             |
| -------------------- | ---------------------- | ------- | ----------------------------------------------------------------------- |
| `<TARGETS>...`       | `WOL_RELAY_TARGETS`    |         | Required. Networks or interfaces to relay between, as interface names or CIDR notation (comma-separated when set via the environment variable) |
| `-l`, `--log-level`  | `WOL_RELAY_LOG_LEVEL`  | `info`  | Log level: `debug`, `info`, `warn`, `error`                             |
| `-F`, `--log-format` | `WOL_RELAY_LOG_FORMAT` | `auto`  | Log format: `auto` (text on a terminal, JSON otherwise), `json`, `text` |
| `-h`, `--help`       |                        |         | Print help and exit                                                     |
| `-V`, `--version`    |                        |         | Print the version and exit                                              |

Targets can also be set via `WOL_RELAY_TARGETS` (comma-separated), e.g. in Docker
Compose:

```yaml
services:
  wol-relay:
    image: ghcr.io/wty2019wty/wol-relay:latest
    network_mode: host
    environment:
      WOL_RELAY_TARGETS: eno1,eno2
```

Logs are written to stdout in one of two formats. Text (the `auto` default on a
terminal) is `[time LEVEL] message key=value ...`; JSON (used when stdout is not a
terminal) is one object per line with `time`, `level`, `message` and event fields such
as `source_ip`, `target_network`, `target_mac` and `packet_size`. `RUST_LOG` overrides
the configured level.

### CIDR Targets

You can also specify networks directly using CIDR notation, including /32 for unicast
relay to individual hosts:

```sh
# Relay between interface eno1 and a remote subnet
sudo ./wol-relay eno1 10.0.0.0/24

# Unicast relay to a specific host
sudo ./wol-relay eno1 192.168.2.5/32

# Mixed interfaces and CIDRs
sudo ./wol-relay eno1 eno2 10.0.0.0/24 172.16.0.10/32
```

## Limitations

- Only IPv4 and UDP port 9 are supported.
- Only standard magic packets are relayed: a 6-byte `FF` header followed by the target
  MAC repeated 16 times (102 bytes), optionally followed by a 4- or 6-byte SecureOn
  password. Anything else is dropped and logged as a parse failure.
- Packets sent by the relay host itself are ignored to prevent relay loops. A WOL
  sender running on the same host is therefore not relayed by this process.
- Multiple relays connected in a ring can still create loops; avoid circular relay
  topologies.
- Overlapping target networks are folded into the larger network. Avoid overlapping
  subnets on different interfaces, where they may represent separate broadcast
  domains.
- Wake-on-LAN has no authentication. Anyone who can send packets on a monitored
  network can trigger relayed wake packets.
- Interface names are case-sensitive on Unix and case-insensitive on Windows.

## Requirements

- Linux or Windows (x86_64 and ARM64)
- Rust 1.88+ (for building from source)
- Sufficient privileges to access network interfaces and send broadcast packets

## Development

- Run tests:

  ```sh
  cargo test
  ```

- Build Docker image:

  ```sh
  docker build -t wol-relay .
  ```

## Proxmox OCI Entrypoint

```sh
/bin/sh -c "sleep 5 && exec /usr/local/bin/wol-relay eth0 eth1"
```
