# Overview: MT7531's model and boundaries under the DSA framework

## 1. DSA's three layers

```
   Application   br0 / VLAN / FDB / tc filter
                 │  (standard netlink interface, usable by anyone)
   Framework     DSA core: translates requests into switchdev objects
                 │  dsa_switch_ops callbacks
   Driver        drivers/net/dsa/mt7530.c
                 │  regmap reads/writes
   Hardware      MT7531 (MT7530/MT7621/MT7531/MT7988/EN7581 share one driver)
```

Key roles:

- **conduit (master)**: the SoC-side Ethernet MAC; on the N30 PRO it is `gmac0` (`2500base-x` + fixed-link 2500), corresponding to the netdev in Linux that "really has a MAC" (usually called `eth0` or `wan`, depending on the DTS).
- **CPU port**: the switch-side port connected to the conduit; on the MT7530 family it is usually port 6 (`GMAC5`/`GMAC6` depending on model). Users never see it, but every frame entering or leaving the SoC goes through it.
- **user port**: the RJ45 ports on the panel, `lan1`/`lan2`/`lan3`, each an independent netdev; `ethtool -i` shows `driver: mt7530`.
- **tag protocol**: `DSA_TAG_PROTO_MTK`, a 4-byte private header (`MTK_HDR_LEN 4`) identifying which port a frame enters or leaves. This is why the MTU ceiling on user ports is 22 bytes below the theoretical value.

## 2. Port numbering space

`MT7530_NUM_PORTS` is **7**, `MT7530_NUM_PHYS` is **5**:

| Port number | Type | Notes |
| --- | --- | --- |
| 0–4 | Built-in GPHY | Panel RJ45; on the MT7531 these are the 4/5 gigabit ports |
| 5 | GMAC5 / SerDes | Can act as SGMII/2500base-x, or be muxed into a PHY (`p5_mode`) |
| 6 | GMAC6 / CPU | Connects to the SoC conduit; DSA's CPU port |

In the DTS, `reg = <N>` decides which hardware port a user port maps to, and `label` decides the netdev name. **The driver's internal logic uses port numbers, you use names** — look up the correspondence with the commands in chapter 1.

## 3. N30 PRO topology (inference + verification method)

Based on TechInfoDepot and commits for the same-platform NX31:

```
        ┌──────────────┐
  WAN ──┤ SoC internal │── gmac? (not on the switch)
        │   PHY        │
        │   MT7981B    │
        │              │
        │  gmac0       │ 2500base-x + fixed-link
        └──────┬───────┘
               │
        ┌──────┴───────┐
        │   MT7531     │
        │ port6 = CPU  │
        │ port0 lan1   │
        │ port1 lan2   │
        │ port2 lan3   │
        └──────────────┘
```

This yields three hard conclusions:

1. **The WAN port cannot use the switch's VLAN/FDB/mirroring commands**. It is not in the MT7531's port table; `bridge vlan add dev wan` only acts on the software bridge and never touches the chip.
2. **The LAN ports' VLAN member table must include the CPU port**, otherwise frames entering the switch cannot leave toward the SoC — when `port_vlan_filtering` is enabled, the driver forces the port and the CPU port to become VLAN-aware together.
3. **Only 3 ports can be used as mirror source/destination by `tc mirred`**; `mirror->to_local_port` can only take the numbers of these user ports.

Verification method (don't trust the docs, trust the board):

```sh
ip -d link show | grep -A2 -E 'lan[0-9]|wan'
# The dsa section in the output marks the master; a user port's "dsa" line looks like:
#     dsa master eth0

ls -l /sys/class/net/
# lan1 -> ../../devices/platform/soc/.../net/lan1
# Following the symlink shows it hangs under the mdio/mii bus, while wan hangs under gmac

ethtool -i lan1
# driver: mt7530
# version: 6.x
```

## 4. Driver defaults (true right after power-up)

These defaults determine "why the board works as an ordinary switch when nothing is configured":

| Item | Default | Code location |
| --- | --- | --- |
| Learning on all ports | **Off** (`SA_DIS` set) | `mt7530_setup` |
| User port PVID | 0 (`G0_PORT_VID_DEF`) | `mt7530_setup` |
| egress tag | `MT7530_VLAN_EG_CONSISTENT` | `mt7530_setup` |
| VID 0 entry | Created, for VLAN-unaware bridges | `mt7530_setup_vlan0` |
| Mirror local port | Allowed to receive (`LOCAL_EN`) | `MT753X_AGC` |
| link-local frames | Trapped to CPU (BPDU/802.1X PAE) | `mt753x_trap_frames` |

"Learning off by default" is the easiest pitfall: **without attaching a bridge or setting `learning on`, the switch's FDB will not grow entries on its own**, looking like "Hub behavior".

## 5. Capability boundaries: why some commands must fail

DSA's capabilities are not unlimited; they equal the callbacks listed in `mt7530_dsa_ops`. The mainline implementation includes:

`get_sset_count`, `get_eth_mac_stats`, `get_rmon_stats`, `get_eth_ctrl_stats`, `get_stats64`, `set_ageing_time`, `port_enable/disable`, `port_change_mtu`, `port_max_mtu`, `port_stp_state_set`, `port_pre_bridge_flags`, `port_bridge_flags`, `port_bridge_join/leave`, `port_fast_age`, `port_fdb_add/del/dump`, `port_mdb_add/del`, `port_vlan_filtering`, `port_vlan_add/del`, `port_mirror_add/del`, `phylink_get_caps`, `support_eee`, `set_mac_eee`.

**Absent**: `port_lag_join/leave`, `port_setup_tc`, `port_devlink_*`, `port_hsr_*`, `port_txtstamp`, etc. Therefore:

- `ip link add bond0 type bond` + attaching lan1/lan2 → the software bond works, but **the switch does no hardware aggregation**; traffic still goes in and out through one port;
- The shaping/scheduling of `tc qdisc add dev lan1 root ...` is entirely in software; the switch does not participate;
- `devlink` commands (such as `devlink port show`) are not implemented on this driver.

## 6. Comparison with the swconfig era

| Need | swconfig way | DSA way |
| --- | --- | --- |
| See ports | `swconfig dev switch0 show` | `ip -d link show` + `bridge link show` |
| Port on/off | `swconfig ... set port:N enable 0/1` | `ip link set lan1 down/up` |
| VLAN | `swconfig ... vlan N set ports` | `bridge vlan add dev lanX vid N` |
| PVID | `swconfig ... set port:N pvid 1` | `bridge vlan add ... pvid` |
| Port isolation | `swconfig ... set port:N isolation 1` | `bridge link set dev lan1 isolated on` |
| Mirroring | `swconfig ... set port:N mirror 1` | `tc filter ... mirred mirror` |

Remember one sentence: **swconfig is "a private toolbox", DSA is "disguising the switch as a network card"**. The latter can use every standard tool in the ecosystem, but also inherits the semantic limits of standard tools (for example, only the bridge manages VLAN, the network card itself does not).
