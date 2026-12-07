# DSA 全功能矩阵：框架支持什么，MT7531 支持什么

这张表把 **DSA 框架（`dsa_switch_ops`）定义的全部能力**逐项列出，对照 MT7531 驱动（`drivers/net/dsa/mt7530.c`）的实现状态。判定依据是驱动是否注册了对应回调——**没注册回调，框架就不会把请求送进芯片**。

## 状态图例

| 标记 | 含义 |
| --- | --- |
| ✅ | 驱动实现了回调，命令**真下发到 MT7531 芯片** |
| ⚠️ | 命令能执行，但只在**软件层**生效（netdev/内核桥），芯片不参与 |
| ❌ | 不支持，命令报错（`Operation not supported` / `Invalid argument`）或框架直接拒绝 |

---

## 1. 标签协议与芯片生命周期

| 功能 | DSA 框架回调 | 用户侧入口 | MT7531 | 说明 |
| --- | --- | --- | --- | --- |
| 选择标签协议 | `get_tag_protocol` | （内部） | ✅ | 固定返回 `DSA_TAG_PROTO_MTK`，4 字节私有头 |
| 运行时切换标签协议 | `change_tag_protocol` | （内部） | ❌ | 不能从 MTK tag 切到别的协议 |
| 连接标签协议 | `connect_tag_protocol` | （内部） | ❌ | 用框架默认实现 |
| 芯片初始化 | `setup` | （probe 时） | ✅ | 建 VID 0、默认关学习、设 egress tag |
| 芯片销毁 | `teardown` | （卸载时） | ✅ | |
| 挂起/恢复 | `suspend` / `resume` | 电源管理 | ⚠️ | 走框架通用流程，无芯片级特殊处理 |
| 切换主干口 | `port_change_conduit` | （内部） | ❌ | 单 conduit 设计，不能运行时换 master |

## 2. 端口与 PHY

| 功能 | DSA 框架回调 | 用户侧入口 | MT7531 | 说明 |
| --- | --- | --- | --- | --- |
| 端口使能/禁用 | `port_enable` / `port_disable` | `ip link set up/down` | ✅ | 重建端口矩阵、PHY 上下电 |
| phylink 能力声明 | `phylink_get_caps` | （内部） | ✅ | 声明 10/100/1000 与 MII 类型 |
| 固定链路状态 | `phylink_fixed_state` | （内部） | ❌ | 端口都接真实 PHY，不需要 fixed state |
| PHY 标志 | `get_phy_flags` | （内部） | ❌ | 用 PHY 驱动默认 |
| 直接读 PHY 寄存器 | `phy_read` | （内部/ethtool） | ❌ | 内置 GPHY 走独立 PHY 驱动，不经过此回调 |
| 直接写 PHY 寄存器 | `phy_write` | （内部） | ❌ | 同上 |
| 改 MAC 地址 | `port_set_mac_address` | `ip link set address` | ⚠️ | 框架允许改 netdev MAC；无硬件回调，芯片不做端口 MAC 过滤 |
| 改 MTU | `port_change_mtu` | `ip link set mtu` | ✅ | 写 `MT7530_GMACCR` 的 jumbo 字段 |
| MTU 上限 | `port_max_mtu` | （内部） | ✅ | 返回 15338（`15K-14-4-4`） |
| EEE 能力 | `support_eee` | `ethtool --show-eee` | ✅ | |
| 设置 EEE | `set_mac_eee` | `ethtool --set-eee` | ✅ | 真下发 |
| 寄存器转储 | `get_regs_len` / `get_regs` | `ethtool -d` | ❌ | 驱动未实现，`ethtool -d` 报错 |
| 上层设备变更拦截 | `port_prechangeupper` | （内部） | ❌ | 用框架默认 |
| 默认 CPU 口选择 | `preferred_default_local_cpu_port` | （内部） | ❌ | DTS 固定 |

## 3. 统计与自检

| 功能 | DSA 框架回调 | 用户侧入口 | MT7531 | 说明 |
| --- | --- | --- | --- | --- |
| 统计项数量 | `get_sset_count` | （内部） | ✅ | |
| 标准 ethtool 统计 | `get_ethtool_stats` | `ethtool -S` | ⚠️ | 走下面的 RMON/MAC 专用回调拼装 |
| 字符串表 | `get_strings` | （内部） | ✅ | |
| MAC 侧统计 | `get_eth_mac_stats` | `ethtool -S` | ✅ | 单播/组播/广播/字节数 |
| RMON 统计 | `get_rmon_stats` | `ethtool -S` | ✅ | CRC、drop、undersize、jabber 等 |
| 控制层统计 | `get_eth_ctrl_stats` | `ethtool -S` | ✅ | |
| 通用 64 位统计 | `get_stats64` | `ip -s link` | ✅ | |
| PHY 侧统计 | `get_eth_phy_stats` / `get_ethtool_phy_stats` | `ethtool -S` | ❌ | 未实现 |
| 时间戳统计 | `get_ts_stats` | `ethtool -S` | ❌ | 无 PTP |
| PAUSE 帧统计 | `get_pause_stats` | `ethtool -S` | ❌ | 未实现 |
| 硬件自检 | `self_test` | `ethtool -t` | ❌ | 未实现 |
| DSCP→优先级映射 | `port_add_dscp_prio` / `port_get_dscp_prio` / `port_del_dscp_prio` | `dcb` 等 | ❌ | 芯片有 QoS 寄存器但主线驱动未暴露 |

## 4. 桥接与 STP

| 功能 | DSA 框架回调 | 用户侧入口 | MT7531 | 说明 |
| --- | --- | --- | --- | --- |
| 加入网桥 | `port_bridge_join` | `ip link set master br0` | ✅ | 切 Port Matrix 模式、重建成员矩阵 |
| 离开网桥 | `port_bridge_leave` | `ip link set nomaster` | ✅ | 恢复 VLAN-unaware 默认 |
| STP 端口状态 | `port_stp_state_set` | `bridge link set state` | ✅ | 写 `MT7530_SSP_P` 的 `FID_PST` |
| 多生成树（MSTP）实例状态 | `port_mst_state_set` | `bridge mst` | ❌ | 只支持单 STP，无 MSTI |
| 老化时间 | `set_ageing_time` | `ip link set br0 type bridge ageing_time` | ✅ | 全局写 `MT753X_GERLCR` |
| 整口快速老化 | `port_fast_age` | （内部/桥事件） | ✅ | |
| 按 VLAN 快速老化 | `port_vlan_fast_age` | （内部） | ❌ | 未实现 |
| 主机侧泛洪设置 | `port_set_host_flood` | （内部） | ❌ | 用 per-port flags 代替 |
| bridge flags 预检 | `port_pre_bridge_flags` | `bridge link set` | ✅ | 白名单外的位在此被拒 |
| bridge flags 执行 | `port_bridge_flags` | `bridge link set` | ✅ | 见第 9 节逐项 |

## 5. VLAN（802.1Q）

| 功能 | DSA 框架回调 | 用户侧入口 | MT7531 | 说明 |
| --- | --- | --- | --- | --- |
| VLAN 过滤开关 | `port_vlan_filtering` | `ip link set br0 type bridge vlan_filtering` | ✅ | 打开时强制端口+CPU 口一起变 VLAN-aware |
| 加 VLAN 成员 | `port_vlan_add` | `bridge vlan add` | ✅ | 写芯片 VLAN 表与 egress tag |
| 删 VLAN 成员 | `port_vlan_del` | `bridge vlan del` | ✅ | 删 PVID 时回落 VID 0 且只收 tagged |
| VLAN→MSTI 绑定 | `vlan_msti_set` | `bridge vlan global` | ❌ | 无 MSTP |
| 框架内部 802.1Q VLAN | `tag_8021q_vlan_add` / `tag_8021q_vlan_del` | （内部） | ❌ | 驱动用硬件 VLAN，不依赖 tag_8021q |

## 6. FDB（转发数据库）

| 功能 | DSA 框架回调 | 用户侧入口 | MT7531 | 说明 |
| --- | --- | --- | --- | --- |
| 加静态 FDB | `port_fdb_add` | `bridge fdb add` | ✅ | 写 `STATIC_ENT`，表上限 2048 |
| 删 FDB | `port_fdb_del` | `bridge fdb del` | ✅ | 写 `STATIC_EMP` |
| 导出 FDB | `port_fdb_dump` | `bridge fdb show` | ✅ | `FDB_START/NEXT` 迭代 |
| LAG 上的 FDB 加 | `lag_fdb_add` | （内部） | ❌ | 无 LAG |
| LAG 上的 FDB 删 | `lag_fdb_del` | （内部） | ❌ | 无 LAG |

## 7. MDB（组播数据库）

| 功能 | DSA 框架回调 | 用户侧入口 | MT7531 | 说明 |
| --- | --- | --- | --- | --- |
| 加组播成员 | `port_mdb_add` | `bridge mdb add` | ✅ | 读改写 `PORT_MAP_MASK`，多口共享一条 |
| 删组播成员 | `port_mdb_del` | `bridge mdb del` | ✅ | 位图空则 `STATIC_EMP` |

## 8. 端口镜像

| 功能 | DSA 框架回调 | 用户侧入口 | MT7531 | 说明 |
| --- | --- | --- | --- | --- |
| 加镜像 | `port_mirror_add` | `tc filter ... mirred mirror` | ✅ | 入向 `PORT_RX_MIR`、出向 `PORT_TX_MIR` |
| 删镜像 | `port_mirror_del` | `tc filter del` | ✅ | 全拆时关全局镜像使能 |
| 多监控口 | （框架允许，部分芯片支持） | 多条 tc 规则 | ❌ | **硬件只有一个 monitor port 字段**，换目的报 `EEXIST` |

## 9. bridge flags 逐项（`bridge link set`）

这是最容易被忽略的一组：DSA 框架定义了很多 brport 标志位，但 MT7531 的 `port_pre_bridge_flags` 白名单只有 5 个。

| 标志位 | 命令 | MT7531 | 落在哪 |
| --- | --- | --- | --- |
| `BR_LEARNING` | `bridge link set ... learning on/off` | ✅ | `SA_DIS` |
| `BR_FLOOD` | `... flood on/off` | ✅ | `UNU_FFP` |
| `BR_MCAST_FLOOD` | `... mcast_flood on/off` | ✅ | `UNM_FFP` |
| `BR_BCAST_FLOOD` | `... bcast_flood on/off` | ✅ | `BC_FFP` |
| `BR_ISOLATED` | `... isolated on/off` | ✅ | 重建端口矩阵 |
| `BR_LOCKED`（802.1X 锁定/MAB 基础） | `... locked on` | ❌ | 白名单外，`-EINVAL` |
| `BR_MAB`（MAC 认证旁路） | `... mab on` | ❌ | `-EINVAL` |
| `BR_NEIGH_SUPPRESS` | `... neigh_suppress on` | ❌ | `-EINVAL` |
| `BR_HAIRPIN` | `... hairpin on` | ❌ | `-EINVAL` |
| `BR_ROOT_BLOCK` | `... root_block on` | ❌ | `-EINVAL` |
| `BR_BPDU_GUARD` | `... bpdu_guard on` | ❌ | `-EINVAL` |
| `BR_MROUTER` | `... mrouter on` | ❌ | `-EINVAL` |
| `BR_PROXYARP` / `PROXYARP_WIFI` | `... proxyarp on` | ❌ | `-EINVAL` |

## 10. LAG（链路聚合）

| 功能 | DSA 框架回调 | 用户侧入口 | MT7531 | 说明 |
| --- | --- | --- | --- | --- |
| 加入聚合组 | `port_lag_join` | `ip link set master bond0` | ❌ | 未实现 |
| 离开聚合组 | `port_lag_leave` | （内部） | ❌ | 未实现 |
| 聚合状态变更 | `port_lag_change` | （内部） | ❌ | 未实现 |

软件 bond 仍可建（⚠️），但交换机不做硬件哈希，两个口不叠加吞吐。

## 11. HSR / PRP（高可用无缝冗余）

| 功能 | DSA 框架回调 | 用户侧入口 | MT7531 | 说明 |
| --- | --- | --- | --- | --- |
| 加入 HSR | `port_hsr_join` | `ip link add hsr0 type hsr` | ❌ | 未实现 |
| 离开 HSR | `port_hsr_leave` | （内部） | ❌ | 未实现 |

## 12. MRP（媒体冗余协议）

| 功能 | DSA 框架回调 | 用户侧入口 | MT7531 | 说明 |
| --- | --- | --- | --- | --- |
| MRP 实例增删 | `port_mrp_add` / `port_mrp_del` | `bridge mrp` | ❌ | 未实现 |
| MRP ring 角色增删 | `port_mrp_add_ring_role` / `port_mrp_del_ring_role` | `bridge mrp` | ❌ | 未实现 |

## 13. TC 集成：ACL、限速、QoS

| 功能 | DSA 框架回调 | 用户侧入口 | MT7531 | 说明 |
| --- | --- | --- | --- | --- |
| flower 规则添加 | `cls_flower_add` | `tc filter add ... flower` | ❌ | 硬件 ACL 不可用 |
| flower 规则删除 | `cls_flower_del` | `tc filter del` | ❌ | |
| flower 规则统计 | `cls_flower_stats` | `tc -s filter show` | ❌ | |
| 硬件限速（policer） | `port_policer_add` / `port_policer_del` | `tc ... police` | ❌ | 芯片有 per-port 限速寄存器，驱动未暴露 |
| 通用 tc 卸载 | `port_setup_tc` | 各类 `tc qdisc/filter` | ❌ | 未实现 |
| RXNFC 流分类规则 | `get_rxnfc` / `set_rxnfc` | `ethtool -N/-n` | ❌ | 未实现 |

所有 `tc` 规则退化为软件处理（⚠️），消耗 CPU 且吞吐受 netdev 路径限制。

## 14. PTP（精确时间协议 / 1588）

| 功能 | DSA 框架回调 | 用户侧入口 | MT7531 | 说明 |
| --- | --- | --- | --- | --- |
| 硬件时间戳配置读取 | `port_hwtstamp_get` | `ethtool -T` | ❌ | 无 PHC |
| 硬件时间戳配置 | `port_hwtstamp_set` | `hwstamp_ctl` | ❌ | |
| 发送打时间戳 | `port_txtstamp` | （内部） | ❌ | |
| 接收打时间戳 | `port_rxtstamp` | （内部） | ❌ | |

## 15. devlink

| 功能 | DSA 框架回调 | 用户侧入口 | MT7531 | 说明 |
| --- | --- | --- | --- | --- |
| 设备信息 | `devlink_info_get` | `devlink dev info` | ❌ | 未注册 devlink 实例 |
| 参数读写 | `devlink_param_get` / `devlink_param_set` | `devlink param` | ❌ | |
| 共享缓冲池 | `devlink_sb_*` 系列 | `devlink sb` | ❌ | |
| 寄存器 region 快照 | （devlink region API） | `devlink region` | ❌ | 未注册任何 region |

## 16. 多芯片级联（cross-chip）

| 功能 | DSA 框架回调 | MT7531 | 说明 |
| --- | --- | --- | --- |
| 跨芯片桥加入/离开 | `crosschip_bridge_join` / `crosschip_bridge_leave` | ❌ | N30 PRO 只有一颗交换机，用不到 |
| 跨芯片 LAG | `crosschip_lag_join` / `crosschip_lag_leave` / `crosschip_lag_change` | ❌ | 且本驱动不支持 LAG |
| 主干口状态跟踪 | `conduit_state_change` | ⚠️ | 框架默认行为，无芯片级动作 |

---

## 17. 不支持项的替代方案

| 需求 | 现状 | 可行替代 |
| --- | --- | --- |
| 端口硬件限速 | ❌ | 软件 `tc police`（吃 CPU）；或改驱动写 MT7531 ingress rate 寄存器 |
| 802.1X 端口认证 | ❌（无 locked/MAB） | 在主机侧用 `hostapd` 认证，认证后再允许桥端口，交换机不做硬件锁定 |
| 链路聚合 | ❌ | 软件 bond（active-backup 模式最稳，不依赖硬件哈希） |
| ACL 过滤 | ❌ | `tc flower` 软件规则；或在 nftables 里对桥端口做过滤 |
| 多生成树 | ❌ | 单 STP 足够；多实例需求用 VLAN 手工划分拓扑 |
| 寄存器级调试 | ❌（无 ethtool -d/devlink region） | 直接 MDIO 读芯片（C22 地址常见 0x1f），或用配套的 `mtk-switch-dsa` 工具 |
| DSCP QoS | ❌ | 软件 `tc drr/htb`；改驱动可映射到芯片每端口 8 队列 |
| 双监控口镜像 | ❌ | 镜像到一个口，再用软件 bridge 复制第二份 |

## 18. 一条命令自查当前板子的能力

```sh
# 驱动名与版本
ethtool -i lan1
# 实际能用的统计项（能列出的就是已实现的）
ethtool -S lan1 | awk -F: '{print $1}'
# 试一个不支持的标志，看驱动拒绝方式
bridge link set dev lan1 locked on 2>&1
# 试 devlink（无输出即未注册）
devlink dev show
# 试寄存器转储（报错即未实现）
ethtool -d lan1 2>&1
```

判定原则：**同一条命令在不同内核版本上结果可能不同**。本矩阵对应 Linux 主线口径；厂商 BSP（如 `files-5.4` 下的 phylib 版 `mt753x`）连 DSA 都不是，能力面完全不同，不要混用。
