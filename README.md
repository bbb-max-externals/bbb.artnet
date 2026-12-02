# bbb.artnet

> [!WARNING]
> This repository is published as AI-assisted, insufficiently tested work in progress ("AI slop"). Treat it as experimental. Correctness, stability, compatibility, and fitness for production use are not guaranteed.

Max/MSP externals for Art-Net and sACN DMX send/receive.

## Objects

### bbb.artnet.controller

Sends DMX data via Art-Net protocol. Supports broadcast and unicast.

**Inlets/Outlets:**
- inlet 0: `(list/bang/message)` DMX data input
- outlet 0: `(bang/list)` bang on packet transmission; list output for `dump` and `dump_universe`

**Messages:**
- `list` — set DMX values from a list (0–255)
- `bang` — trigger send (in bang mode)
- `channel INDEX VALUE` — set a single channel (1-based by default)
- `setchannel INDEX VALUE` — set without sending (uses `origin`)
- `set V0 V1 ...` — store values without sending
- `set_offset OFFSET V0 V1 ...` — store values at offset (1-based by default)
- `dump` — output current DMX buffer as list from outlet; when remap is enabled, outputs `universe_remap input_start X output_start Y enabled 1` first
- `dump_universe N` — output one Art-Net port-address as `universe N V0 V1 ...`; outputs `num_channels` values
- `set_universe N V0 V1 ...` — store up to 512 values for one Art-Net port-address without sending

**Attributes:**
| Attribute | Default | Description |
|---|---|---|
| `net` | 0 | Art-Net net (0–127) |
| `subnet` | 0 | Art-Net subnet (0–15) |
| `universe` | 0 | Art-Net universe (0–15), legacy/default output start when remap is disabled |
| `input_universe_start` | 1 | First logical universe accepted when `output_universe_start` enables remapping |
| `output_universe_start` | 0 | First 1-based physical/output universe for remapping; 0 disables remap and preserves legacy `net/subnet/universe` behavior |
| `num_universes` | 1 | Number of universes (1–32) |
| `num_channels` | 512 | Channels per universe |
| `sync_universes` | true | Send all universes on any change |
| `blackout` | false | Send all zeros |
| `mode` | 0 (automatic) | Output mode: 0=automatic, 1=bang, 2=update, 3=change, 4=forced |
| `framerate` | 40.0 | Framerate for forced mode |
| `target_ip` | "" | Destination IP (empty=broadcast, broadcast addr=broadcast, unicast addr=unicast) |
| `bind_ip` | "" | Local IP to bind (empty=auto-detect from target_ip subnet) |
| `send_only` | false | Send ArtDmx from an ephemeral UDP socket without binding/listening on Art-Net port 6454; disables the managed node receive/control path |
| `origin` | 1 | Channel index origin: 1=1-based, 0=0-based |
| `osc_port` | 0 | OSC receive port (0 = disabled) |
| `osc_bind_ip` | 0.0.0.0 | OSC listen address |
| `verbose` | false | Enable verbose logging (not yet implemented) |

**Art-Net socket behavior:**
- Default mode uses the shared managed Art-Net node and binds UDP port `6454`. That is the correct path when you need normal Art-Net node/control behavior.
- `@send_only 1` sends only ArtDmx packets from an ephemeral source port and does **not** bind/listen on `6454`.
- In `@send_only 1`, an explicit `target_ip` is the destination IPv4 address, including a directed broadcast such as `172.21.255.255` on a `172.21.0.0/16` subnet. An empty target sends to `255.255.255.255`.
- In `@send_only 1`, a non-empty `bind_ip` binds the sender to that local IPv4 address with source port `0` (an OS-assigned ephemeral port). This selects the source interface without occupying or listening on Art-Net port `6454`. With an empty `bind_ip`, OS routing chooses the outgoing interface.
- ArtDmx `Sequence` is enabled and tracked per final Art-Net port-address: it starts at `1`, increments to `255`, then wraps to `1`. It intentionally never emits `0`, because `0` disables sequence tracking.
- With `@send_only 1 @mode 4`, a socket or bind failure leaves the frame timer running. Each tick tries the current DMX values, so output resumes at the latest levels when the interface becomes available. The Max console reports the first failure and the first successful frame after it.
- Universe remapping is available at the sender boundary: `@input_universe_start 1 @output_universe_start 101` maps logical `universe 1..13` data to output universes `101..113`. Remap attributes are user-facing 1-based; Art-Net converts to 0-based Port-Address internally at the final protocol boundary.
- `@output_universe_start 0` disables remapping and preserves existing `net/subnet/universe` behavior. This compatibility escape hatch is deliberate; do not remove it unless you want to break existing patches.

**OSC addresses** (when `osc_port` is set):
`/list`, `/set`, `/bang`, `/channel`, `/setchannel`, `/set_offset`, `/dump`, `/dump_universe`, `/set_universe`, `/blackout`

### bbb.artnet.node

Receives DMX data via Art-Net protocol.

**Inlets/Outlets:**
- inlet 0: `(bang)` request output in bang mode
- outlet 0: `(list)` DMX values as list of integers

**Messages:**
- `bang` — output current data (in bang mode)
- `dump_universe N` — output one Art-Net port-address as `universe N V0 V1 ...`; outputs `num_channels` values
- `set_universe N V0 V1 ...` — store up to 512 values for one Art-Net port-address without outputting

**Attributes:**
| Attribute | Default | Description |
|---|---|---|
| `net` | 0 | Art-Net net (0–127) |
| `subnet` | 0 | Art-Net subnet (0–15) |
| `universe` | 0 | Art-Net universe (0–15) |
| `num_universes` | 1 | Number of universes to receive (1–32) |
| `num_channels` | 512 | Channels to output |
| `sync_universes` | true | Wait for all universes before output |
| `mode` | 1 (update) | Output mode: 0=automatic, 1=update, 2=bang, 3=change, 4=forced |
| `framerate` | 40.0 | Framerate for forced mode |
| `target_ip` | "" | Destination IP for filter (empty = receive from all) |
| `bind_ip` | "" | Local IP to bind (empty = auto-detect) |
| `osc_port` | 0 | OSC receive port (0 = disabled) |
| `osc_bind_ip` | 0.0.0.0 | OSC listen address |
| `verbose` | false | Enable verbose logging (not yet implemented) |

**OSC addresses** (when `osc_port` is set):
`/bang`, `/dump_universe`, `/set_universe`

### bbb.artnet.rdm

RDM controller over Art-Net. Discovers and controls RDM devices.

**Inlets/Outlets:**
- inlet 0: `(messages)` RDM commands
- outlet 0: `(response/uids/ack)` RDM data
- outlet 1: `(nack/timeout/error)` RDM status

**Messages:**
- `discover` / `tod` — discover RDM devices
- `identify UID [0/1]` — GET/SET IDENTIFY_DEVICE
- `start_address UID [ADDR]` — GET/SET DMX_START_ADDRESS
- `label UID [TEXT]` — GET/SET DEVICE_LABEL
- `device_info UID` — GET DEVICE_INFO
- `manufacturer_label UID` — GET MANUFACTURER_LABEL
- `software_version UID` — GET SOFTWARE_VERSION_LABEL
- `get UID PID` — generic RDM GET
- `set UID PID VAL ...` — generic RDM SET
- `mute UID` / `unmute` — DISC_MUTE / DISC_UN_MUTE

**Attributes:**
| Attribute | Default | Description |
|---|---|---|
| `net` | 0 | Art-Net net (0–127) |
| `subnet` | 0 | Art-Net subnet (0–15) |
| `universe` | 0 | Art-Net universe (0–15) |
| `target_ip` | "" | Destination IP (empty=broadcast) |
| `bind_ip` | "" | Local IP to bind (empty=auto-detect) |
| `source_uid` | bbbb:00000001 | RDM controller source UID |
| `timeout` | 2000 | RDM response timeout (ms) |
| `verbose` | false | Enable verbose logging (not yet implemented) |

**Output format:**
- data_out: `response UID PID d0 d1 ...` | `uids UID1 UID2 ...`
- status_out: `nack UID PID REASON` | `timeout UID PID` | `error MESSAGE`

### bbb.sacn.controller

Sends DMX data via sACN (E1.31) protocol.

**Inlets/Outlets:**
- inlet 0: `(list/bang/message)` DMX data input
- outlet 0: `(bang/list)` bang on packet transmission; list output for `dump_universe`

**Messages:**
- `list` — set DMX values from a list
- `bang` — trigger send (in bang mode)
- `channel INDEX VALUE` — set a single channel
- `setchannel INDEX VALUE` — set without sending (uses `origin`)
- `set V0 V1 ...` — store values without sending
- `set_offset OFFSET V0 V1 ...` — store values at offset
- `dump` — output current DMX buffer as list from outlet; when remap is enabled, outputs `universe_remap input_start X output_start Y enabled 1` first
- `dump_universe N` — output one sACN universe as `universe N V0 V1 ...`; outputs `num_channels` values
- `set_universe N V0 V1 ...` — store up to 512 values for one sACN universe without sending

**Attributes:**
| Attribute | Default | Description |
|---|---|---|
| `universe` | 1 | sACN universe (1–63999), legacy/default output start when remap is disabled |
| `input_universe_start` | 1 | First logical universe accepted when `output_universe_start` enables remapping |
| `output_universe_start` | 0 | First physical/output sACN universe for remapping; 0 disables remap and preserves legacy `universe` behavior |
| `num_universes` | 1 | Number of universes |
| `num_channels` | 512 | Channels per universe |
| `sync_universes` | true | Sync all universes on change |
| `blackout` | false | Send all zeros |
| `mode` | 0 | Output mode: 0=automatic, 1=bang, 2=update, 3=change, 4=forced |
| `framerate` | 40.0 | Framerate for forced mode |
| `priority` | 100 | sACN priority (0–200) |
| `source_name` | bbb.sacn.controller | sACN source name |
| `target_ip` | "" | Destination IP (empty = per-universe multicast, unicast addr = unicast, multicast addr = explicit multicast) |
| `bind_ip` | "" | Local interface IP for outgoing sACN (binds socket and sets multicast interface) |
| `send_only` | true | API parity with Art-Net; sACN controller is already send-only and this does not change socket behavior |
| `origin` | 1 | Channel index origin: 1=1-based, 0=0-based |
| `unicast` | false | Legacy compatibility: use `unicast_ip` when `target_ip` is empty |
| `unicast_ip` | 127.0.0.1 | Legacy destination IP for unicast |

**sACN destination behavior:**
- sACN uses UDP port `5568`, not Art-Net's UDP port `6454`. In Wireshark, use `udp.port == 5568`; Art-Net packets show as `ArtDMX`, sACN/E1.31 packets do not.
- `@target_ip ""` sends each universe to its standard multicast address `239.255.<universe_hi>.<universe_lo>`.
- `@target_ip 127.0.0.1` or another unicast address sends every configured universe to that one address.
- `@target_ip 239.255.0.13` sends every configured universe to that explicit multicast address; normally leave `target_ip` empty for per-universe multicast.
- `@bind_ip A.B.C.D` selects the outgoing local interface and is also applied as `IP_MULTICAST_IF` for multicast.
- `@send_only` exists for API parity with `bbb.artnet.controller`; sACN controller does not listen for control packets and never binds UDP port `5568` as a receiver.
- Universe remapping is available at the sender boundary: `@input_universe_start 1 @output_universe_start 101` maps logical `universe 1..13` data to sACN universes `101..113`.
- `@output_universe_start 0` disables remapping and preserves existing `universe` behavior.
- Example forced unicast for logical universes 1-13 remapped to 101-113: `bbb.sacn.controller @target_ip 127.0.0.1 @num_universes 13 @mode 4 @input_universe_start 1 @output_universe_start 101`.

The sACN packet encode/decode and minimal UDP transport layers live in [`2bbb/bbb-sacn`](https://github.com/2bbb/bbb-sacn) and are consumed here as a submodule. Max-specific buffering, modes, and outlet/thread dispatch remain in this repository.

### bbb.sacn.node

Receives DMX data via sACN (E1.31) protocol.

**Inlets/Outlets:**
- inlet 0: `(bang/message)` request or mutate current data
- outlet 0: `(list)` DMX values as list of integers

**Messages:**
- `bang` — output current data (in bang mode)
- `dump_universe N` — output one sACN universe as `universe N V0 V1 ...`; outputs `num_channels` values
- `set_universe N V0 V1 ...` — store up to 512 values for one sACN universe without outputting

**Attributes:**
| Attribute | Default | Description |
|---|---|---|
| `universe` | 1 | sACN universe (1–63999) |
| `num_universes` | 1 | Number of universes |
| `num_channels` | 512 | Channels to output |
| `sync_universes` | true | Wait for all universes before output |
| `mode` | update | Output mode: update, bang, automatic, change, forced |
| `bind_ip` | "" | Local interface IP for incoming multicast (binds receiver socket and multicast membership; empty = all interfaces) |

## Build

### Prerequisites

- macOS or Windows
- CMake 3.19+
- macOS: Xcode CLI tools
- Windows: Visual Studio 2022

### Setup

```bash
git clone <repo-url> bbb.artnet
cd bbb.artnet
git submodule update --init --recursive
git clone https://github.com/2bbb/asio.git deps/osc/third-party/asio
```

### Build

```bash
mkdir build && cd build
cmake ..
cmake --build . --config Release
```

Built externals are output to `externals/`.

## Project Structure

```
bbb.artnet/
├── CMakeLists.txt
├── deps/
│   ├── bbb-artnet/       # Art-Net protocol/node helper library (submodule)
│   ├── bbb-sacn/         # sACN packet/UDP transport helper library (submodule)
│   ├── min-api/          # Max min-api (submodule)
│   └── osc/              # bbb-osc (submodule) + asio
├── source/
│   ├── bbb/              # shared headers for this package
│   └── projects/         # external source per object
├── help/                 # help files for Max
├── externals/            # build output (.mxo / .mxe64)
└── scripts/              # help file generator
```

## Acknowledgments

This project was inspired by imp.dmx by David Butler. His work on DMX over Art-Net for Max/MSP provided valuable reference during development.

## Third-Party Licenses

| Library | Author | License |
|---|---|---|
| [min-api](https://github.com/Cycling74/min-api) | Cycling '74 | MIT |
| [max-sdk-base](https://github.com/Cycling74/max-sdk-base) | Cycling '74 | MIT |
| [bbb-artnet](https://github.com/2bbb/bbb-artnet) | 2bit | MIT |
| [bbb-sacn](https://github.com/2bbb/bbb-sacn) | 2bit | MIT |
| [bbb-osc](https://github.com/2bbb/bbb-osc) | 2bit | MIT |
| [asio](https://github.com/chriskohlhoff/asio) | Christopher M. Kohlhoff | BSL-1.0 |
| [oscpp](https://github.com/kaoskorobase/oscpp) | kaoskorobase | MIT |
| [bit_by_bit](https://github.com/2bbb/bit_by_bit) | 2bit | MIT |

## License

MIT License. See [LICENSE](LICENSE) for details.
