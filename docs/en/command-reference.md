# MT7531 DSA Command Reference (N30 PRO real-device view)

Conventions: `lan1`/`lan2`/`lan3` are the three user ports of the MT7531, and `wan` is the SoC-side port (not on the switch). If your board uses different port names, replace them throughout; the mapping between hardware port numbers and names is in chapter 1.

Each command gives three things: **syntax**, **a paste-ready example**, and **expected output/pitfalls**.

---

## 1. See the topology first

### 1.1 List all network interfaces and their DSA attributes

```sh
ip -d link show
```

Focus on two lines:

```
2: lan1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 ...
    dsa master eth0
    dsa slave
```

- `dsa master eth0`: this user port's conduit is `eth0`. Every frame enters from `lan1`, gets a 4-byte MTK tag, and leaves the SoC through `eth0`.
- `dsa slave`: marks it as a DSA user port, **not an ordinary network card**.
- `wan`, which has no `dsa` wording: directly connected to the SoC MAC, unrelated to the switch.

See only user ports:

```sh
ip -d link show | awk '/dsa slave/{print prev} {prev=$0}'
```

### 1.2 Confirm the driver and chip

```sh
ethtool -i lan1
```

```
driver: mt7530
version: 6.6.63
firmware-version:
bus-info: mdio_bus/0-1f
```

`driver: mt7530` means it goes through the DSA driver (`mt7530.c` manages MT7530/MT7621/MT7531 at once). The MDIO address in `bus-info` (commonly `0-1f` on the MT7531) is the chip's C22 address.

```sh
dmesg | grep -i mt7530
```

```
[    2.310115] mt7530 mdio-bus:00: configuring for fixed/2500base-x link mode
[    2.317642] mt7530 mdio-bus:00: Link is Up - 2.5Gbps/Full - flow control rx/tx
[    2.334008] mt7530 mdio-bus:00: attached PHY driver [MediaTek MT7530 PHY] ...
```

### 1.3 Look up the mapping between port numbers and names

A DSA user port's `ifindex` is not the hardware port number; don't confuse them. The most reliable method is reading the OF node:

```sh
for n in lan1 lan2 lan3; do
  printf "%s: reg=" "$n"
  cat /sys/class/net/$n/device/of_node/reg 2>/dev/null | od -An -tu4
done
```

The output looks like `lan1: reg=   0`, `lan2: reg= 1`, `lan3: reg= 2` (MT7531 ports 0/1/2). If the `of_node` is unreadable, fall back to the order in which `mt7530` registers user ports in `dmesg`, or cross-check with the bridge view below.

```sh
bridge link show
```

```
3: lan1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 master br0 state forwarding priority 32 cost 2
4: lan2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 master br0 state forwarding priority 32 cost 2
```

`bridge link show` only lists ports already attached to a bridge; `master br0` and `state` are the fastest way to tell "who manages this port now".

### 1.4 See what is actually in the chip (indirect method)

The driver does not expose a register file, but the VLAN table and FDB can be inferred:

```sh
bridge vlan show
bridge fdb show | head -20
```

If `bridge vlan show` has only one `br0` line and no `lanX` entries, VLAN filtering is not yet enabled (see chapter 5); at that point the chip contains only the VID 0 entry created at init.

---

## 2. Port on/off, speed, duplex, flow control

### 2.1 Turn a port on/off

```sh
ip link set lan1 down     # Off: PHY powered down, link down, port_disable in the chip
ip link set lan1 up       # On: renegotiate, port_enable
ip link show lan1
```

```
3: lan1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 state UP mode DEFAULT group default qlen 1000
    link/ether 00:11:22:33:44:55 brd ff:ff:ff:ff:ff:ff
```

Pitfall: after `down`, `bridge link show` still lists the port (bridge membership is retained), but `state` becomes `disabled`. In the driver, `port_disable` clears the port matrix, and it is rebuilt from the current bridge members only on `up` — so **attach the bridge before bringing it up**; reversing the order causes a brief outage.

### 2.2 See current link capabilities

```sh
ethtool lan1
```

```
Settings for lan1:
	Supported ports: [ TP ]
	Supported link modes:   10baseT/Half 10baseT/Full
	                        100baseT/Half 100baseT/Full
	                        1000baseT/Full
	Supported pause frame use: Symmetric
	Supports auto-negotiation: Yes
	Advertised link modes:  10baseT/Half ... 1000baseT/Full
	Advertised pause frame use: Symmetric
	Speed: 1000Mb/s
	Duplex: Full
	Auto-negotiation: on
	Link detected: yes
```

The MT7531's built-in GPHY only goes to 1000baseT, no 2.5G — 2.5G is only on the port5/6 SerDes side (used on the N30 PRO to connect the SoC).

### 2.3 Force speed/duplex (turn off autoneg)

```sh
ethtool -s lan1 speed 100 duplex full autoneg off
ethtool lan1 | grep -E 'Speed|Duplex|Auto'
```

```
	Speed: 100Mb/s
	Duplex: Full
	Auto-negotiation: off
```

Pitfall: the peer must be fixed too, otherwise half-duplex/packet loss. After changing, it is advisable to `ip link set lan1 down && ip link set lan1 up` so phylink resolves again.

### 2.4 Restore autoneg

```sh
ethtool -s lan1 autoneg on
```

### 2.5 Flow control (PAUSE frames)

```sh
ethtool -a lan1          # View
ethtool -A lan1 rx off tx off   # Off
ethtool -A lan1 rx on tx on     # On
```

```
Pause parameters for lan1:
	Autonegotiate:	on
	RX:		on
	TX:		on
```

The MT7531's pause is a PHY-side capability (`Supported pause frame use: Symmetric`), separate from SoC-side flow control; don't change only one end.

### 2.6 EEE (energy efficient ethernet)

```sh
ethtool --show-eee lan1
ethtool --set-eee lan1 eee off
ethtool --set-eee lan1 eee on tx-lpi on tx-timer 100
```

```
EEE Settings for lan1:
	EEE status: enabled - active
	Tx LPI: 100 (us)
	Supported EEE link modes:  100baseT/Full 1000baseT/Full
	Advertised EEE link modes:  100baseT/Full 1000baseT/Full
	Link partner advertised EEE link modes:  100baseT/Full
```

The driver implements `support_eee` / `set_mac_eee`, so EEE is **really pushed to the chip**, not faked in software. Pitfall: some Realtek/cheap PHY peers intermittently drop packets after EEE is on; the first troubleshooting step is to turn it off.

---

## 3. MTU and jumbo frames

### 3.1 Change the MTU

```sh
ip link set lan1 mtu 9000
ip link show lan1 | head -1
```

```
3: lan1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9000 ...
```

The driver's `port_change_mtu` writes `MAX_RX_JUMBO` and `MAX_RX_PKT_LEN_JUMBO` into `MT7530_GMACCR`, and sets the maximum frame length for the port. **The ceiling is `MT7530_MAX_MTU` = 15338 bytes** (`15*1024 - ETH_HLEN(14) - ETH_FCS_LEN(4) - MTK_HDR_LEN(4)`).

Try exceeding the limit:

```sh
ip link set lan1 mtu 16000
# RTNETLINK answers: Invalid argument
```

Because `port_max_mtu` returns 15338, `ip` rejects it in user space.

### 3.2 Whole-link consistency

Jumbo frames require changing every stage: switch user ports, bridge, conduit, and the peer.

```sh
ip link set br0 mtu 9000
ip link set eth0 mtu 9000
ip link set lan1 mtu 9000 && ip link set lan2 mtu 9000 && ip link set lan3 mtu 9000
```

Pitfall: the bridge's MTU takes the minimum of its members; if one port is missed, the whole path stays at 1500. Verify segment by segment with `ping -M do -s 8972` (8972 + 8 ICMP + 20 IP = 9000).

### 3.3 Restore

```sh
ip link set lan1 mtu 1500
```

An MTU change resets the port, interrupting forwarding for a few hundred milliseconds.

---

## 4. MAC address

### 4.1 Change a user port's MAC

```sh
ip link set lan1 address 02:11:22:33:44:01
ip link show lan1 | grep link/ether
```

```
    link/ether 02:11:22:33:44:01 brd ff:ff:ff:ff:ff:ff
```

A DSA user port inherits the conduit's MAC by default, or the value given by `mac-address` in the DTS. Changing the MAC also affects the learning behavior in the FDB for entries destined to that address; this is commonly used to distinguish ports when capturing.

### 4.2 Change the bridge MAC

```sh
ip link set br0 address 02:11:22:33:44:00
```

The bridge MAC determines the source address of frames sent by the bridge itself (STP BPDU, ARP requests), and does not affect switch forwarding logic.

---

## 5. VLAN: filtering, member table, PVID

The MT7531's VLAN is a trio of **per-port member bitmap + per-port PVID + egress tag policy**. DSA maps them into the `bridge vlan` syntax.

### 5.1 Enable VLAN filtering (prerequisite)

```sh
ip link set br0 type bridge vlan_filtering 1
bridge vlan show
```

```
port    vlan-id
br0     1
        default
lan1    1 PVID Egress Untagged
lan2    1 PVID Egress Untagged
lan3    1 PVID Egress Untagged
```

When `vlan_filtering` is off, `bridge vlan add` is only software bookkeeping; nothing moves in the chip. On `port_vlan_filtering(true)`, the driver makes the port and the CPU port VLAN-aware together, and writes the PVID into `MT7530_PPBV1_P`.

### 5.2 Add a VLAN member (tagged)

```sh
bridge vlan add dev lan1 vid 100
bridge vlan add dev lan2 vid 100
bridge vlan show dev lan1
```

```
port    vlan-id
lan1    1 PVID Egress Untagged
        100
```

`100` has no `PVID`/`Egress Untagged` marks, meaning the port sends and receives VID 100 with a tag.

### 5.3 Set the PVID and untagged egress

```sh
bridge vlan add dev lan1 vid 100 pvid
bridge vlan show dev lan1
```

```
port    vlan-id
lan1    100 PVID
        1
```

With only `pvid`, whether egress is untagged depends on the default policy (`MT7530_VLAN_EG_CONSISTENT`). To explicitly remove the tag:

```sh
bridge vlan add dev lan1 vid 100 pvid untagged
```

```
lan1    100 PVID Egress Untagged
```

Note: a port can have only one PVID. Adding `pvid` for vid 200 removes the PVID mark of 100.

### 5.4 Remove a VLAN

```sh
bridge vlan del dev lan1 vid 100
```

Driver behavior (important): if what is removed is exactly the port's PVID, `port_vlan_del` restores the PVID to `G0_PORT_VID_DEF` (0), and **in VLAN-aware mode makes the port accept only tagged frames** (`MT7530_VLAN_ACC_TAGGED`). The result: all untagged frames the port receives afterward are dropped.

The correct way is to give the new PVID first, then remove the old one:

```sh
bridge vlan add dev lan1 vid 200 pvid untagged
bridge vlan del dev lan1 vid 100
```

### 5.5 Typical topology: three-port isolation + one shared VLAN

```sh
# Enable filtering
ip link set br0 type bridge vlan_filtering 1
# Clear the defaults
bridge vlan del dev lan1 vid 1
bridge vlan del dev lan2 vid 1
bridge vlan del dev lan3 vid 1
# lan1 goes on VLAN 10 (untagged to the home), lan2/lan3 on VLAN 20
bridge vlan add dev lan1 vid 10 pvid untagged
bridge vlan add dev lan2 vid 20 pvid untagged
bridge vlan add dev lan3 vid 20 pvid untagged
# The CPU port must be a member of both VLANs, otherwise it cannot reach the SoC
bridge vlan add dev eth0 vid 10
bridge vlan add dev eth0 vid 20
bridge vlan show
```

If the CPU port line is missed, the symptom is "two ports can ping each other but neither can ping the gateway" — because frames cannot reach the SoC, and `rx_drop` in `ethtool -S` climbs.

### 5.6 See whether it really takes effect on the chip side

```sh
bridge -j vlan show | python3 -m json.tool | head -40
```

The `pvid` and `flags` fields in the JSON confirm the marks. Together with `bridge fdb show` to see whether addresses are learned under a VID, consistency between the two basically confirms the entry is pushed.

---

## 6. FDB: static entries, ageing, dump

The entry limit is **2048** (`MT7530_NUM_FDB_RECORDS`), IVL mode (independent learning per VID). The dump iterates through `MT7530_FDB_START/NEXT`.

### 6.1 See the current table

```sh
bridge fdb show dev lan1
```

```
00:11:22:33:44:55 vlan 1 master br0 permanent
aa:bb:cc:dd:ee:ff vlan 100 master br0
```

`permanent` is a static entry (`STATIC_ENT`); unmarked ones are dynamic learned entries. Note that during dump the driver only returns entries where `port_mask & BIT(port)` hits, so the same MAC with multiple port members appears once on each port.

### 6.2 Add a static entry

```sh
bridge fdb add 00:11:22:33:44:55 dev lan1 vlan 100
bridge fdb show dev lan1 | grep 00:11:22
```

```
00:11:22:33:44:55 vlan 100 master br0 permanent
```

`bridge fdb add` is static (permanent) by default, equivalent to writing `STATIC_ENT`. For a dynamic entry, add `dynamic`:

```sh
bridge fdb add aa:bb:cc:dd:ee:01 dev lan2 vlan 100 dynamic
```

### 6.3 Remove a static entry

```sh
bridge fdb del 00:11:22:33:44:55 dev lan1 vlan 100
```

The driver writes `STATIC_EMP` to clear it. Pitfall: `bridge fdb del` must carry `dev`, otherwise the kernel does not know which port's member bit to remove.

### 6.4 Ageing time

```sh
ip link set br0 type bridge ageing_time 3000   # Unit 1/100 second = 30 seconds
bridge -j link show | grep ageing
```

Default 300 seconds (30000). The driver's `set_ageing_time` directly writes `MT753X_GERLCR`, a **global** parameter; one change affects all ports.

Set 0 to disable ageing (entries never time out; once the 2048 are full, new addresses cannot be learned):

```sh
ip link set br0 type bridge ageing_time 0
```

### 6.5 Manually flush a port's learned results

```sh
bridge fdb del 00:11:22:33:44:55 dev lan1    # One entry
bridge link set dev lan1 learning off        # Stop learning on the whole port
```

`bridge link set ... learning off` goes through `port_bridge_flags`'s `BR_LEARNING`, landing on the `SA_DIS` register bit. This is the fastest switch for troubleshooting "MAC flapping".

---

## 7. MDB: multicast members

### 7.1 Add a multicast member

```sh
bridge mdb add dev br0 port lan2 grp 239.1.1.1 permanent
bridge mdb show dev br0
```

```
dev br0 port lan2 grp 239.1.1.1 permanent
```

The driver's `port_mdb_add` first reads `PORT_MAP_MASK` of `MT7530_ATRD` by MAC, ORs in this port's bit, then writes `STATIC_ENT` — so **the same multicast MAC across multiple ports is one bitmap-shared entry**, not multiple.

### 7.2 Remove a member

```sh
bridge mdb del dev br0 port lan2 grp 239.1.1.1
```

After the bitmap is cleared, the driver writes back `STATIC_EMP`, releasing the entry.

### 7.3 Relationship with IGMP/MLD snooping

```sh
ip link set br0 type bridge mcast_igmp_version 2
echo 1 > /sys/class/net/br0/bridge/multicast_snooping 2>/dev/null || \
  ip link set br0 type bridge mcast_snooping 1
```

Kernel snooping is responsible for "listening to IGMP frames to decide who wants it", and after deciding, pushes to the chip through `port_mdb_add`; `bridge mdb add` manually inserts one, and the two share the same table. Don't manually insert while also enabling snooping to delete — they will fight.

---

## 8. STP: port state

The driver maps `BR_STATE_*` to `MT7530_STP_*`, writing into `FID_PST(FID_BRIDGED)` of `MT7530_SSP_P(port)`.

| `bridge link set state` | Kernel state | Chip value |
| --- | --- | --- |
| 0 | disabled | `MT7530_STP_DISABLED` |
| 1 | blocking | `MT7530_STP_BLOCKING` |
| 2 | listening / learning shared | `MT7530_STP_LISTENING`(1) / `LEARNING`(2) |
| 3 | forwarding | `MT7530_STP_FORWARDING` |

### 8.1 Enable STP

```sh
ip link set br0 type bridge stp_state 1
bridge link show
```

```
3: lan1: ... master br0 state forwarding ...
```

`stp_state 1` starts the kernel STP state machine; ports go listening first, forwarding after about 30 seconds.

### 8.2 Manually lock the state (for debugging)

```sh
bridge link set dev lan1 state 3   # Force forwarding
bridge link set dev lan1 state 1   # Force blocking (equivalent to unplugging, but the link stays)
```

Pitfall: a manually set state is overwritten by the STP state machine on the next tick. To make it stable, first set `stp_state` to 0 (STP off), then set the state manually.

### 8.3 Disable STP

```sh
ip link set br0 type bridge stp_state 0
```

All ports go straight to forwarding; the chip's `FID_PST` writes 3.

---

## 9. bridge flags: learning, flooding, isolation

The driver's whitelist has only five: `BR_LEARNING`, `BR_FLOOD`, `BR_MCAST_FLOOD`, `BR_BCAST_FLOOD`, `BR_ISOLATED`. Others (such as `BR_PORT_LOCKED`) make `port_pre_bridge_flags` directly return `-EINVAL`, and the command reports `not supported`.

### 9.1 Turn off unicast flooding

```sh
bridge link set dev lan1 flood off
bridge link show dev lan1
```

Lands on `UNU_FFP(BIT(port))` of `MT753X_MFC`. Effect: unknown unicast no longer leaves through this port, only ports hit by the FDB.

### 9.2 Turn off multicast/broadcast flooding

```sh
bridge link set dev lan1 mcast_flood off
bridge link set dev lan1 bcast_flood off
```

Landing on `UNM_FFP` / `BC_FFP` respectively. After turning off `bcast_flood`, ARP broadcasts do not leave this port, and **devices on that port lose contact completely** (unless there is static ARP/FDB); use with care.

### 9.3 Port isolation (mutually unreachable within the same bridge)

```sh
bridge link set dev lan2 isolated on
bridge link set dev lan3 isolated on
```

The driver's `mt7530_update_port_member` rebuilds the port matrix: when both ports are `isolated`, each other's bits are removed from `p->pm`, leaving only the CPU port. Effects:

- lan2 ↔ lan3 unreachable (chip-level isolation, not through the CPU);
- lan2 → wan reachable (out through the CPU port).

This is the standard way to have "each LAN port on its own subnet but all able to reach the internet".

### 9.4 Restore

```sh
bridge link set dev lan2 isolated off
bridge link set dev lan1 flood on
```

### 9.5 See all flags at once

```sh
bridge -j link show | python3 -m json.tool
```

Find the `"flags"` array; items that do not appear are on by default.

---

## 10. Port mirroring

**Hard limit: only one monitor port is supported.** In the driver's `mt753x_port_mirror_add`, if the global `MT753X_MIRROR_REG` is already enabled and the monitor port differs from this request, it directly returns `-EEXIST`; repeatedly adding the same source port also returns `-EEXIST`.

### 10.1 Mirror lan1's ingress traffic to lan2

```sh
tc qdisc add dev lan1 clsact
tc filter add dev lan1 ingress protocol all matchall action mirred egress mirror dev lan2
```

- `clsact`: attaches a "classify-only, no queue" qdisc to this port, the mount point for `tc filter`;
- `matchall`: matches all frames;
- `mirred egress mirror dev lan2`: copies one copy out through `lan2`. DSA translates it into `PORT_RX_MIR` + the global mirror register set to `to_local_port = lan2`.

Verify:

```sh
tc filter show dev lan1 ingress
bridge fdb show dev lan2 | wc -l      # The mirror port can see the source port's MAC
```

### 10.2 Mirror egress at the same time

```sh
tc filter add dev lan1 egress protocol all matchall action mirred egress mirror dev lan2
```

Lands on `PORT_TX_MIR`. Ingress and egress are two independent bits; you can enable only one.

### 10.3 Change the monitor port (must remove first)

```sh
tc filter del dev lan1 ingress
tc qdisc del dev lan1 clsact
tc qdisc add dev lan1 clsact
tc filter add dev lan1 ingress protocol all matchall action mirred egress mirror dev lan3
```

Adding another rule pointing to lan3 on an existing mirror gives:

```
RTNETLINK answers: File exists
```

This is the driver's `-EEXIST`, not a `tc` bug.

### 10.4 Multiple sources, one destination

```sh
for s in lan1 lan3; do
  tc qdisc add dev $s clsact
  tc filter add dev $s ingress protocol all matchall action mirred egress mirror dev lan2
done
```

Legal: source ports can be multiple, destination port only one.

### 10.5 Remove all

```sh
for s in lan1 lan2 lan3; do tc qdisc del dev $s clsact 2>/dev/null; done
```

After removal, the driver clears `MT753X_MIRROR_EN` when both `mirror_rx`/`mirror_tx` return to zero.

Pitfall: the mirror port (lan2) itself also receives normal traffic; when capturing, use `tcpdump -i lan2 -p` to turn off promiscuous mode, then filter by source MAC, otherwise mirrored and local flows get mixed.

---

## 11. Hardware stats

### 11.1 Port MIB

```sh
ethtool -S lan1
```

```
NIC statistics:
     tx_drop: 0
     tx_crc_err: 0
     tx_unicast: 12034
     tx_multicast: 88
     tx_broadcast: 4021
     tx_collision: 0
     tx_bytes: 8844221
     rx_drop: 3
     rx_filtering: 0
     rx_unicast: 9912
     rx_multicast: 120
     rx_broadcast: 4402
     rx_crc_err: 1
     ...
```

The fields come from the `MT7530_PORT_MIB_COUNTER` register group (`mt7530_get_rmon_stats` / `get_eth_mac_stats` / `get_eth_ctrl_stats`). Troubleshooting focuses on four:

| Field | Meaning | Climbing means |
| --- | --- | --- |
| `rx_crc_err` | Rx CRC error | Cable/peer PHY problem |
| `rx_drop` | Rx dropped | Buffer full or VLAN member mismatch |
| `tx_drop` | Tx dropped | Egress congestion or port down |
| `rx_filtering` | Filtered | VLAN/STP blocked it |

### 11.2 Generic counters

```sh
ip -s link show lan1
```

```
3: lan1: ...
    RX:  bytes packets errors dropped  missed   mcast
      8844221   12034      1       3       0     120
    TX:  bytes packets errors dropped carrier collsns
     9921003    9912      0       0       0       0
```

`ip -s` is kernel software counting; `ethtool -S` is chip registers. When the two don't match, first suspect the byte-count difference caused by the DSA tag header (4 bytes/frame).

### 11.3 Mind the cache

The driver uses `stats_work` to read registers lazily (`stats_lock` protects the cache), so `ethtool -S` numbers are **not real-time**, about 1 second apart. High-frequency polling reads the same value; don't misjudge it as "no traffic".

### 11.4 Clear counters

The MT7531's MIB are read-only cumulative registers with no clear bit. To zero them, you can only restart the chip (reload the driver) or record a baseline and take the difference:

```sh
ethtool -S lan1 | awk -F: '/rx_drop/{print $2}' > /tmp/base.txt
```

---

## 12. Explicitly unsupported features

Commands will fail, or "look successful but are not actually pushed"; this is spelled out once to avoid repeated tries. The full DSA framework callback comparison (with each callback name, error method and workaround) is in `feature-matrix.md`.

### 12.1 Link aggregation (LAG)

```sh
ip link add bond0 type bond mode 802.3ad
ip link set lan1 master bond0
```

The software bond can be created, but the driver has no `port_lag_join`, and the switch **does no hardware aggregation**. Consequence: the two ports forward independently; the bond's hash only decides from which netdev to send, throughput does not stack, and reordering may occur. For real aggregation, you must switch to a switch chip supporting LAG.

### 12.2 tc shaping / QoS hardware offload

```sh
tc qdisc add dev lan1 root tbf rate 100mbit burst 32k latency 10ms
```

The command succeeds, but everything is in software (`sch_tbf`); the switch does not participate in rate limiting. For real hardware limiting, the MT7531 has per-port ingress rate limiting registers, but the mainline driver doesn't expose them; you can only modify the driver or write registers directly.

### 12.3 devlink

```sh
devlink port show
```

No output or no device error — the driver registered no devlink instance.

### 12.4 Hardware ACL / flow table

There is no `FLOW_BLOCK` support of `port_setup_tc`; `tc filter ... flower action drop` only drops in software, and the chip's ACL table is unused.

### 12.5 Multiple-destination port mirroring

See chapter 10; hardware has only one monitor port field and cannot "mirror one flow to two ports". For two copies, one port can only be software-forwarded again.

---

## 13. Troubleshooting checklist

Run in order; it locates 80% of "no connectivity".

```sh
# 1. Physical layer
ethtool lan1 | grep -E 'Link detected|Speed|Duplex'

# 2. Whether the port is off
ip link show lan1 | head -1

# 3. Whether it is in a bridge and its state
bridge link show dev lan1

# 4. Whether VLAN filtering is on and members are correct (especially the CPU port)
bridge vlan show

# 5. Whether the FDB learned the peer
bridge fdb show dev lan1 | grep <peer-MAC>

# 6. Whether chip counters show drops
ethtool -S lan1 | grep -E 'drop|crc|filtering'

# 7. Whether the driver reported errors
dmesg | grep -iE 'mt7530|dsa' | tail -30

# 8. Whether mirroring was accidentally enabled, diverting traffic
tc filter show dev lan1 ingress
```

Several typical symptoms and their causes:

| Symptom | Most likely cause | Verify |
| --- | --- | --- |
| Two ports ping each other, but not the gateway | CPU port not in the VLAN member table | `bridge vlan show` for the conduit |
| One port receives no packets at all | PVID removed, fell back to 0 and tagged-only | `bridge vlan show dev lanX` |
| Broadcasts don't leave a port | `bcast_flood off` | `bridge -j link show` |
| New device MAC not learned | `learning off` or ageing 0 with full table | `bridge link show`, `bridge fdb show \| wc -l` |
| Adding a second mirror destination reports File exists | Hardware supports only one monitor port | Remove and rebuild |
| Changing MTU reports Invalid argument | Exceeds 15338 | `ip link show` for mtu |

---

## Appendix: one-page cheat sheet

```sh
# Topology
ip -d link show; ethtool -i lan1; bridge link show

# Ports
ip link set lan1 up|down
ethtool -s lan1 speed 100 duplex full autoneg off
ethtool -a lan1; ethtool -A lan1 rx off tx off
ethtool --show-eee lan1; ethtool --set-eee lan1 eee off
ip link set lan1 mtu 9000            # Ceiling 15338
ip link set lan1 address 02:11:22:33:44:01

# VLAN
ip link set br0 type bridge vlan_filtering 1
bridge vlan add dev lan1 vid 100 [pvid] [untagged]
bridge vlan del dev lan1 vid 100
bridge vlan show

# FDB / MDB
bridge fdb add|del <mac> dev lan1 vlan 100 [static|dynamic]
bridge fdb show dev lan1
bridge mdb add|del dev br0 port lan2 grp 239.1.1.1
ip link set br0 type bridge ageing_time 3000

# STP / flags
ip link set br0 type bridge stp_state 1
bridge link set dev lan1 state 3
bridge link set dev lan1 learning off flood off mcast_flood off bcast_flood off isolated on

# Mirroring (single monitor port)
tc qdisc add dev lan1 clsact
tc filter add dev lan1 ingress protocol all matchall action mirred egress mirror dev lan2
tc filter del dev lan1 ingress; tc qdisc del dev lan1 clsact

# Stats
ethtool -S lan1; ip -s link show lan1
```
