# MT7531 DSA Control Guide (Netcore N30 PRO example)

**English** · [简体中文](README.zh-Hans.md) · [繁體中文](README.zh-Hant.md)

A hands-on manual for embedded Linux network debuggers: **how to control every feature of the MT7531 switch with standard Linux tools (`ip` / `bridge` / `ethtool` / `tc`) under the DSA framework**. Every command comes with parameter notes, a paste-ready example and expected output, plus driver-level limitations and pitfalls.

## Why DSA, not swconfig

On older firmware (the OpenWrt 18.06/19.07 era, the `mt753x` phylib driver), the MT7531 was controlled through `swconfig`, relying on vendor-private ioctls. Newer kernels (from Linux 5.x, OpenWrt 21.02+) attach it to **DSA (Distributed Switch Architecture)**: the switch becomes a `dsa_switch`, each physical port maps to a `dsa_port`, and the kernel translates VLAN, FDB, STP and mirroring requests into switchdev operations, landed on chip registers by `drivers/net/dsa/mt7530.c`.

This means:

- There is no longer a single "one tool does everything" entry point like `swconfig`; features are split across the subcommands of `bridge`, `ip`, `ethtool` and `tc`;
- What can and cannot be done depends entirely on which callbacks the driver's `dsa_switch_ops` exposes — when a command returns `Operation not supported`, it usually means the feature is simply not implemented;
- Port names are no longer fixed as `eth0/eth1`; they are determined by the DTS `label` (on the N30 PRO they are `lan1`–`lan3` plus `wan`).

## Target board: Netcore N30 PRO

| Item | Spec |
| --- | --- |
| SoC | MediaTek MT7981B, 2×Cortex-A53 @1.3GHz |
| Switch | MediaTek **MT7531** (7-port numbering space, 5 built-in GPHYs) |
| Ethernet | 3×1GbE LAN (behind MT7531) + 1×1GbE WAN (via the SoC-side MAC/PHY) |
| Flash | ESMT F50L1G41LB 128MiB NAND |
| RAM | ESMT M15T2G16128A DDR3 256MB |
| Wireless | MT7981B built-in 2.4G + 5G, AX3000 |

The same-platform netis NX31 is a good reference: its 3 LAN ports are provided by the MT7531AE, while the WAN uses the SoC's internal PHY, with gmac0 connected to the switch through `2500base-x` + `fixed-link 2500/full`. **The N30 PRO WAN is also not on the switch** — this directly determines which ports accept `bridge vlan` operations and which do not.

Port naming can differ across batches/firmware; the first thing after connecting is always `ip -d link show`, see chapter 1 of `docs/en/command-reference.md`.

## Directory layout

```
Openwrt-DSA-Control-Guide/
├── README.md
├── LICENSE
├── .gitignore
└── docs/en/
    ├── overview.md            # DSA model, MT7531 capability boundaries, N30 PRO topology
    ├── command-reference.md   # 13 chapters of hands-on operation: commands + params + examples + pitfalls
    └── feature-matrix.md      # Full DSA feature matrix: framework capabilities vs MT7531 support
```

## Quick start

```sh
# 1. See the topology: which ports are DSA user ports and which is the CPU port (conduit)
ip -d link show

# 2. Confirm the driver is mt7530
ethtool -i lan1

# 3. Attach the three LAN ports to a bridge; give the bridge an IP (DSA user ports cannot hold IPs)
ip link add br0 type bridge
ip link set lan1 master br0
ip link set lan2 master br0
ip link set lan3 master br0
ip link set br0 up
ip addr add 192.168.1.1/24 dev br0

# 4. See the FDB entries forwarded by the switch
bridge fdb show dev lan1

# 5. See the hardware MIB counters
ethtool -S lan1
```

## Capability list (from mainline `mt7530_dsa_ops`)

| Feature | Supported | User-side entry |
| --- | --- | --- |
| Port up/down | Yes | `ip link set` |
| Speed/duplex/autoneg | Yes (PHY side) | `ethtool -s` |
| MTU (up to 15338) | Yes | `ip link set mtu` |
| MAC address | Yes | `ip link set address` |
| VLAN filtering and member table | Yes | `bridge vlan` |
| FDB (static entries/ageing/dump) | Yes | `bridge fdb` |
| MDB (multicast members) | Yes | `bridge mdb` |
| STP port state | Yes | `bridge link set state` |
| bridge flags (learning/flood/isolated etc.) | 5 items | `bridge link set` |
| Port mirroring | Yes, but **only one monitor port** | `tc ... mirred` |
| EEE | Yes | `ethtool --set-eee` |
| Hardware stats (MIB/RMON) | Yes | `ethtool -S` |
| LAG / link aggregation | **No** | no `port_lag_join` |
| tc QoS hardware offload | **No** | no `port_setup_tc` |
| Hardware ACL | **No** | none |

The table lists only common items. For the **full set of DSA framework callbacks (including LAG, HSR, MRP, PTP, devlink, flower ACL, policer, MSTP, locked/MAB, etc.) checked against MT7531**, see `docs/en/feature-matrix.md`: 16 feature domains, each marked ✅ pushed to hardware / ⚠️ software only / ❌ unsupported.

## Command sources and disclaimer

- Driver behavior is based on mainline Linux `drivers/net/dsa/mt7530.c` / `mt7530.h` (`MT7530_NUM_PORTS 7`, `MT7530_NUM_PHYS 5`, `MT7530_NUM_FDB_RECORDS 2048`, `MT7530_MAX_MTU 15338`);
- Hardware specs are based on the TechInfoDepot Netcore N30PRO entry and the same-platform NX31 OpenWrt commits;
- Example output is illustrative; concrete values (port numbers, PHY addresses, counter values) will necessarily differ on your board — **trust the live device output**;
- Changing bridges, VLANs or enabling mirroring briefly interrupts forwarding; schedule such operations in maintenance windows on production systems.

## License

MIT, see `LICENSE`.

---

## Donate

**English:** If you would like to donate to me:

**简体中文：** 如果你想捐赠支持我：

**繁體中文：** 如果你想捐贈支持我：

- USDT (BEP20): `0xf411865df639a6c39ba628856c4b193a3f7779a0`
- USDT (TRC20): `TCcHxQaE9As3a2nUBPYXXgue4HsPeHot8s`
- USDT (ERC20): `0xf411865df639a6c39ba628856c4b193a3f7779a0`
- HKD (FPS): Bank `930 EPAYLINKS TECHNOLOGY CO., LIMITED`; Account `ricklou2@outlook.com`
