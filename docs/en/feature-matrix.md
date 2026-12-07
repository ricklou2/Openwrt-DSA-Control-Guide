# Full DSA feature matrix: what the framework supports, what the MT7531 supports

This table lists **every capability defined by the DSA framework (`dsa_switch_ops`)** against the implementation status of the MT7531 driver (`drivers/net/dsa/mt7530.c`). The criterion is whether the driver registers the corresponding callback — **without a registered callback, the framework will not send the request into the chip**.

## Status legend

| Mark | Meaning |
| --- | --- |
| ✅ | The driver implements the callback; the command is **really pushed to the MT7531 chip** |
| ⚠️ | The command runs but only takes effect in the **software layer** (netdev/kernel bridge); the chip does not participate |
| ❌ | Unsupported; the command errors (`Operation not supported` / `Invalid argument`) or the framework rejects it outright |

---

## 1. Tag protocol and chip lifecycle

| Feature | DSA framework callback | User-side entry | MT7531 | Notes |
| --- | --- | --- | --- | --- |
| Select tag protocol | `get_tag_protocol` | (internal) | ✅ | Always returns `DSA_TAG_PROTO_MTK`, 4-byte private header |
| Switch tag protocol at runtime | `change_tag_protocol` | (internal) | ❌ | Cannot switch from MTK tag to another protocol |
| Connect tag protocol | `connect_tag_protocol` | (internal) | ❌ | Uses the framework default |
| Chip init | `setup` | (at probe) | ✅ | Creates VID 0, learning off by default, sets egress tag |
| Chip teardown | `teardown` | (at unload) | ✅ | |
| Suspend/resume | `suspend` / `resume` | Power management | ⚠️ | Goes through the generic framework flow, no chip-specific handling |
| Switch conduit | `port_change_conduit` | (internal) | ❌ | Single-conduit design; cannot change master at runtime |

## 2. Ports and PHY

| Feature | DSA framework callback | User-side entry | MT7531 | Notes |
| --- | --- | --- | --- | --- |
| Port enable/disable | `port_enable` / `port_disable` | `ip link set up/down` | ✅ | Rebuilds the port matrix, powers PHY up/down |
| phylink capability declaration | `phylink_get_caps` | (internal) | ✅ | Declares 10/100/1000 and MII types |
| Fixed link state | `phylink_fixed_state` | (internal) | ❌ | All ports connect to real PHYs; no fixed state needed |
| PHY flags | `get_phy_flags` | (internal) | ❌ | Uses PHY driver defaults |
| Direct PHY register read | `phy_read` | (internal/ethtool) | ❌ | Built-in GPHY goes through a separate PHY driver, not this callback |
| Direct PHY register write | `phy_write` | (internal) | ❌ | Same as above |
| Change MAC address | `port_set_mac_address` | `ip link set address` | ⚠️ | The framework allows changing the netdev MAC; no hardware callback, the chip does no per-port MAC filtering |
| Change MTU | `port_change_mtu` | `ip link set mtu` | ✅ | Writes the jumbo field of `MT7530_GMACCR` |
| MTU ceiling | `port_max_mtu` | (internal) | ✅ | Returns 15338 (`15K-14-4-4`) |
| EEE capability | `support_eee` | `ethtool --show-eee` | ✅ | |
| Set EEE | `set_mac_eee` | `ethtool --set-eee` | ✅ | Really pushed |
| Register dump | `get_regs_len` / `get_regs` | `ethtool -d` | ❌ | Not implemented by the driver; `ethtool -d` errors |
| Upper-device change interception | `port_prechangeupper` | (internal) | ❌ | Uses the framework default |
| Default CPU port selection | `preferred_default_local_cpu_port` | (internal) | ❌ | Fixed in DTS |

## 3. Stats and self-test

| Feature | DSA framework callback | User-side entry | MT7531 | Notes |
| --- | --- | --- | --- | --- |
| Number of stat items | `get_sset_count` | (internal) | ✅ | |
| Standard ethtool stats | `get_ethtool_stats` | `ethtool -S` | ⚠️ | Assembled through the dedicated RMON/MAC callbacks below |
| String table | `get_strings` | (internal) | ✅ | |
| MAC-side stats | `get_eth_mac_stats` | `ethtool -S` | ✅ | Unicast/multicast/broadcast/byte counts |
| RMON stats | `get_rmon_stats` | `ethtool -S` | ✅ | CRC, drop, undersize, jabber, etc. |
| Control-layer stats | `get_eth_ctrl_stats` | `ethtool -S` | ✅ | |
| Generic 64-bit stats | `get_stats64` | `ip -s link` | ✅ | |
| PHY-side stats | `get_eth_phy_stats` / `get_ethtool_phy_stats` | `ethtool -S` | ❌ | Not implemented |
| Timestamp stats | `get_ts_stats` | `ethtool -S` | ❌ | No PTP |
| PAUSE frame stats | `get_pause_stats` | `ethtool -S` | ❌ | Not implemented |
| Hardware self-test | `self_test` | `ethtool -t` | ❌ | Not implemented |
| DSCP→priority mapping | `port_add_dscp_prio` / `port_get_dscp_prio` / `port_del_dscp_prio` | `dcb`, etc. | ❌ | The chip has QoS registers but the mainline driver does not expose them |

## 4. Bridging and STP

| Feature | DSA framework callback | User-side entry | MT7531 | Notes |
| --- | --- | --- | --- | --- |
| Join bridge | `port_bridge_join` | `ip link set master br0` | ✅ | Switches Port Matrix mode, rebuilds the member matrix |
| Leave bridge | `port_bridge_leave` | `ip link set nomaster` | ✅ | Restores the VLAN-unaware default |
| STP port state | `port_stp_state_set` | `bridge link set state` | ✅ | Writes `FID_PST` of `MT7530_SSP_P` |
| MSTP instance state | `port_mst_state_set` | `bridge mst` | ❌ | Only single STP, no MSTI |
| Ageing time | `set_ageing_time` | `ip link set br0 type bridge ageing_time` | ✅ | Globally writes `MT753X_GERLCR` |
| Per-port fast ageing | `port_fast_age` | (internal/bridge event) | ✅ | |
| Per-VLAN fast ageing | `port_vlan_fast_age` | (internal) | ❌ | Not implemented |
| Host-side flood setting | `port_set_host_flood` | (internal) | ❌ | Use per-port flags instead |
| bridge flags pre-check | `port_pre_bridge_flags` | `bridge link set` | ✅ | Bits outside the whitelist are rejected here |
| bridge flags execution | `port_bridge_flags` | `bridge link set` | ✅ | Item by item in section 9 |

## 5. VLAN (802.1Q)

| Feature | DSA framework callback | User-side entry | MT7531 | Notes |
| --- | --- | --- | --- | --- |
| VLAN filtering on/off | `port_vlan_filtering` | `ip link set br0 type bridge vlan_filtering` | ✅ | When enabled, forces the port and CPU port to become VLAN-aware together |
| Add VLAN member | `port_vlan_add` | `bridge vlan add` | ✅ | Writes the chip VLAN table and egress tag |
| Remove VLAN member | `port_vlan_del` | `bridge vlan del` | ✅ | When deleting the PVID, falls back to VID 0 and accepts only tagged |
| VLAN→MSTI binding | `vlan_msti_set` | `bridge vlan global` | ❌ | No MSTP |
| Framework-internal 802.1Q VLAN | `tag_8021q_vlan_add` / `tag_8021q_vlan_del` | (internal) | ❌ | The driver uses hardware VLAN, not tag_8021q |

## 6. FDB (forwarding database)

| Feature | DSA framework callback | User-side entry | MT7531 | Notes |
| --- | --- | --- | --- | --- |
| Add static FDB | `port_fdb_add` | `bridge fdb add` | ✅ | Writes `STATIC_ENT`, table limit 2048 |
| Remove FDB | `port_fdb_del` | `bridge fdb del` | ✅ | Writes `STATIC_EMP` |
| Dump FDB | `port_fdb_dump` | `bridge fdb show` | ✅ | Iterates with `FDB_START/NEXT` |
| FDB add on LAG | `lag_fdb_add` | (internal) | ❌ | No LAG |
| FDB remove on LAG | `lag_fdb_del` | (internal) | ❌ | No LAG |

## 7. MDB (multicast database)

| Feature | DSA framework callback | User-side entry | MT7531 | Notes |
| --- | --- | --- | --- | --- |
| Add multicast member | `port_mdb_add` | `bridge mdb add` | ✅ | Read-modify-writes `PORT_MAP_MASK`; multiple ports share one entry |
| Remove multicast member | `port_mdb_del` | `bridge mdb del` | ✅ | When the bitmap is empty, `STATIC_EMP` |

## 8. Port mirroring

| Feature | DSA framework callback | User-side entry | MT7531 | Notes |
| --- | --- | --- | --- | --- |
| Add mirror | `port_mirror_add` | `tc filter ... mirred mirror` | ✅ | Ingress `PORT_RX_MIR`, egress `PORT_TX_MIR` |
| Remove mirror | `port_mirror_del` | `tc filter del` | ✅ | When all are removed, turns off global mirror enable |
| Multiple monitor ports | (framework allows; some chips support) | Multiple tc rules | ❌ | **Hardware has only one monitor port field**; changing destination returns `EEXIST` |

## 9. bridge flags item by item (`bridge link set`)

This is the most easily overlooked group: the DSA framework defines many brport flags, but the MT7531's `port_pre_bridge_flags` whitelist has only 5.

| Flag | Command | MT7531 | Lands on |
| --- | --- | --- | --- |
| `BR_LEARNING` | `bridge link set ... learning on/off` | ✅ | `SA_DIS` |
| `BR_FLOOD` | `... flood on/off` | ✅ | `UNU_FFP` |
| `BR_MCAST_FLOOD` | `... mcast_flood on/off` | ✅ | `UNM_FFP` |
| `BR_BCAST_FLOOD` | `... bcast_flood on/off` | ✅ | `BC_FFP` |
| `BR_ISOLATED` | `... isolated on/off` | ✅ | Rebuilds the port matrix |
| `BR_LOCKED` (802.1X lock/MAB basis) | `... locked on` | ❌ | Outside whitelist, `-EINVAL` |
| `BR_MAB` (MAC auth bypass) | `... mab on` | ❌ | `-EINVAL` |
| `BR_NEIGH_SUPPRESS` | `... neigh_suppress on` | ❌ | `-EINVAL` |
| `BR_HAIRPIN` | `... hairpin on` | ❌ | `-EINVAL` |
| `BR_ROOT_BLOCK` | `... root_block on` | ❌ | `-EINVAL` |
| `BR_BPDU_GUARD` | `... bpdu_guard on` | ❌ | `-EINVAL` |
| `BR_MROUTER` | `... mrouter on` | ❌ | `-EINVAL` |
| `BR_PROXYARP` / `PROXYARP_WIFI` | `... proxyarp on` | ❌ | `-EINVAL` |

## 10. LAG (link aggregation)

| Feature | DSA framework callback | User-side entry | MT7531 | Notes |
| --- | --- | --- | --- | --- |
| Join aggregation group | `port_lag_join` | `ip link set master bond0` | ❌ | Not implemented |
| Leave aggregation group | `port_lag_leave` | (internal) | ❌ | Not implemented |
| Aggregation state change | `port_lag_change` | (internal) | ❌ | Not implemented |

A software bond can still be created (⚠️), but the switch does no hardware hashing; the two ports do not stack throughput.

## 11. HSR / PRP (high-availability seamless redundancy)

| Feature | DSA framework callback | User-side entry | MT7531 | Notes |
| --- | --- | --- | --- | --- |
| Join HSR | `port_hsr_join` | `ip link add hsr0 type hsr` | ❌ | Not implemented |
| Leave HSR | `port_hsr_leave` | (internal) | ❌ | Not implemented |

## 12. MRP (media redundancy protocol)

| Feature | DSA framework callback | User-side entry | MT7531 | Notes |
| --- | --- | --- | --- | --- |
| MRP instance add/remove | `port_mrp_add` / `port_mrp_del` | `bridge mrp` | ❌ | Not implemented |
| MRP ring role add/remove | `port_mrp_add_ring_role` / `port_mrp_del_ring_role` | `bridge mrp` | ❌ | Not implemented |

## 13. TC integration: ACL, rate limiting, QoS

| Feature | DSA framework callback | User-side entry | MT7531 | Notes |
| --- | --- | --- | --- | --- |
| flower rule add | `cls_flower_add` | `tc filter add ... flower` | ❌ | Hardware ACL unavailable |
| flower rule delete | `cls_flower_del` | `tc filter del` | ❌ | |
| flower rule stats | `cls_flower_stats` | `tc -s filter show` | ❌ | |
| Hardware rate limiting (policer) | `port_policer_add` / `port_policer_del` | `tc ... police` | ❌ | The chip has per-port rate limit registers; the driver does not expose them |
| Generic tc offload | `port_setup_tc` | Various `tc qdisc/filter` | ❌ | Not implemented |
| RXNFC flow classification rules | `get_rxnfc` / `set_rxnfc` | `ethtool -N/-n` | ❌ | Not implemented |

All `tc` rules degrade to software processing (⚠️), consuming CPU and with throughput limited by the netdev path.

## 14. PTP (precision time protocol / 1588)

| Feature | DSA framework callback | User-side entry | MT7531 | Notes |
| --- | --- | --- | --- | --- |
| Hardware timestamp config read | `port_hwtstamp_get` | `ethtool -T` | ❌ | No PHC |
| Hardware timestamp config | `port_hwtstamp_set` | `hwstamp_ctl` | ❌ | |
| Tx timestamp | `port_txtstamp` | (internal) | ❌ | |
| Rx timestamp | `port_rxtstamp` | (internal) | ❌ | |

## 15. devlink

| Feature | DSA framework callback | User-side entry | MT7531 | Notes |
| --- | --- | --- | --- | --- |
| Device info | `devlink_info_get` | `devlink dev info` | ❌ | No devlink instance registered |
| Parameter read/write | `devlink_param_get` / `devlink_param_set` | `devlink param` | ❌ | |
| Shared buffer pool | `devlink_sb_*` series | `devlink sb` | ❌ | |
| Register region snapshot | (devlink region API) | `devlink region` | ❌ | No region registered |

## 16. Multi-chip cascading (cross-chip)

| Feature | DSA framework callback | MT7531 | Notes |
| --- | --- | --- | --- |
| Cross-chip bridge join/leave | `crosschip_bridge_join` / `crosschip_bridge_leave` | ❌ | The N30 PRO has only one switch; not needed |
| Cross-chip LAG | `crosschip_lag_join` / `crosschip_lag_leave` / `crosschip_lag_change` | ❌ | And this driver does not support LAG |
| Conduit state tracking | `conduit_state_change` | ⚠️ | Framework default behavior, no chip-level action |

---

## 17. Workarounds for unsupported items

| Need | Status | Viable alternative |
| --- | --- | --- |
| Per-port hardware rate limiting | ❌ | Software `tc police` (eats CPU); or modify the driver to write the MT7531 ingress rate registers |
| 802.1X port authentication | ❌ (no locked/MAB) | Authenticate on the host with `hostapd`, then allow the bridge port; the switch does no hardware lock |
| Link aggregation | ❌ | Software bond (active-backup mode is most stable, no hardware hash dependency) |
| ACL filtering | ❌ | Software `tc flower` rules; or filter on bridge ports in nftables |
| Multiple spanning trees | ❌ | Single STP is enough; for multi-instance needs, manually divide topology with VLAN |
| Register-level debugging | ❌ (no ethtool -d/devlink region) | Read the chip directly over MDIO (C22 address commonly 0x1f), or use the companion `mtk-switch-dsa` tool |
| DSCP QoS | ❌ | Software `tc drr/htb`; a driver change can map to the chip's 8 per-port queues |
| Dual-monitor-port mirroring | ❌ | Mirror to one port, then replicate the second copy with a software bridge |

## 18. One command to self-check the current board's capabilities

```sh
# Driver name and version
ethtool -i lan1
# The stats actually usable (whatever is listed is implemented)
ethtool -S lan1 | awk -F: '{print $1}'
# Try an unsupported flag to see how the driver rejects
bridge link set dev lan1 locked on 2>&1
# Try devlink (no output means not registered)
devlink dev show
# Try register dump (an error means not implemented)
ethtool -d lan1 2>&1
```

Judgment principle: **the same command may give different results across kernel versions**. This matrix reflects the mainline Linux view; vendor BSPs (such as the phylib `mt753x` under `files-5.4`) are not even DSA, with a completely different capability surface — do not mix them.
