# 概览：MT7531 在 DSA 框架下的模型与边界

## 1. DSA 的三层结构

```
   应用层     br0 / VLAN / FDB / tc filter
              │  （标准 netlink 接口，谁都能用）
   框架层     DSA core：把请求翻译成 switchdev 对象
              │  dsa_switch_ops 回调
   驱动层     drivers/net/dsa/mt7530.c
              │  regmap 读写
   硬件层     MT7531（MT7530/MT7621/MT7531/MT7988/EN7581 共用一套驱动）
```

关键角色：

- **conduit（主干口 / master）**：SoC 侧的以太网 MAC，N30 PRO 上是 `gmac0`（`2500base-x` + fixed-link 2500），对应 Linux 里那个"真正有 MAC"的 netdev（通常叫 `eth0` 或 `wan`，取决于 DTS）。
- **CPU port**：交换机侧连接 conduit 的端口，MT7530 系列通常是 port 6（`GMAC5`/`GMAC6` 视型号而定），用户看不到它，但所有进出 SoC 的帧都走它。
- **user port**：面板上的 RJ45，`lan1`/`lan2`/`lan3`，每个都是独立 netdev，`ethtool -i` 显示 `driver: mt7530`。
- **tag 协议**：`DSA_TAG_PROTO_MTK`，4 字节私有头（`MTK_HDR_LEN 4`），标识帧从哪个口进出。这就是为什么用户口的 MTU 上限比理论值少 22 字节。

## 2. 端口编号空间

`MT7530_NUM_PORTS` 是 **7**，`MT7530_NUM_PHYS` 是 **5**：

| 端口号 | 类型 | 说明 |
| --- | --- | --- |
| 0–4 | 内置 GPHY | 面板 RJ45，MT7531 上就是那 4/5 个千兆口 |
| 5 | GMAC5 / SerDes | 可作 SGMII/2500base-x，也可 mux 成 PHY（`p5_mode`） |
| 6 | GMAC6 / CPU | 接 SoC 的 conduit，DSA 的 CPU port |

DTS 里 `reg = <N>` 决定用户口对应哪个硬件端口，`label` 决定 netdev 名字。**驱动内部逻辑用端口号，你用名字**——两者的对应关系用第 1 章的命令查。

## 3. N30 PRO 的拓扑（推断 + 验证方法）

依据 TechInfoDepot 与同平台 NX31 的提交：

```
        ┌──────────────┐
  WAN ──┤ SoC 内部 PHY │── gmac? （不在交换机上）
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

由此得到三条硬结论：

1. **WAN 口不能用交换机的 VLAN/FDB/镜像命令**。它不在 MT7531 的端口表里，`bridge vlan add dev wan` 只会作用在软件桥，不会碰芯片。
2. **LAN 口的 VLAN 成员表里必须包含 CPU port**，否则帧进了交换机出不去 SoC——驱动在 `port_vlan_filtering` 打开时会强制把端口和 CPU 口一起切成 VLAN-aware。
3. **只有 3 个口能被 `tc mirred` 当镜像源/目的**，`mirror->to_local_port` 只能取这几个 user port 的编号。

验证方法（不要信文档，信板子）：

```sh
ip -d link show | grep -A2 -E 'lan[0-9]|wan'
# 输出里 dsa 段会标 master，user port 的 "dsa" 行形如：
#     dsa master eth0

ls -l /sys/class/net/
# lan1 -> ../../devices/platform/soc/.../net/lan1
# 顺着 symlink 能看出它挂在 mdio/mii 总线下，而 wan 挂在 gmac 下

ethtool -i lan1
# driver: mt7530
# version: 6.x
```

## 4. 驱动的默认状态（上电即如此）

这些默认值决定了"什么都不配的时候，板子为什么能当普通交换机用"：

| 项目 | 默认 | 代码位置 |
| --- | --- | --- |
| 所有端口学习 | **关闭**（`SA_DIS` 置位） | `mt7530_setup` |
| 用户口 PVID | 0（`G0_PORT_VID_DEF`） | `mt7530_setup` |
| egress tag | `MT7530_VLAN_EG_CONSISTENT` | `mt7530_setup` |
| VID 0 表项 | 建立，供 VLAN-unaware 网桥使用 | `mt7530_setup_vlan0` |
| 镜像本地口 | 允许接收（`LOCAL_EN`） | `MT753X_AGC` |
| link-local 帧 | trap 到 CPU（BPDU/802.1X PAE） | `mt753x_trap_frames` |

"默认关学习"是最容易踩的坑：**不挂网桥、不设 `learning on` 时，交换机的 FDB 不会自己长表项**，看起来像"Hub 行为"。

## 5. 能力边界：为什么有些命令一定失败

DSA 的能力不是无限的，它等于 `mt7530_dsa_ops` 里列出的回调。主线实现包含：

`get_sset_count`、`get_eth_mac_stats`、`get_rmon_stats`、`get_eth_ctrl_stats`、`get_stats64`、`set_ageing_time`、`port_enable/disable`、`port_change_mtu`、`port_max_mtu`、`port_stp_state_set`、`port_pre_bridge_flags`、`port_bridge_flags`、`port_bridge_join/leave`、`port_fast_age`、`port_fdb_add/del/dump`、`port_mdb_add/del`、`port_vlan_filtering`、`port_vlan_add/del`、`port_mirror_add/del`、`phylink_get_caps`、`support_eee`、`set_mac_eee`。

**没有**：`port_lag_join/leave`、`port_setup_tc`、`port_devlink_*`、`port_hsr_*`、`port_txtstamp` 等。所以：

- `ip link add bond0 type bond` + 把 lan1/lan2 挂进去 → 软件 bond 能工作，但**交换机不会做硬件聚合**，流量仍然一进一出走同一个口；
- `tc qdisc add dev lan1 root ...` 的整形/调度全部在软件层，交换机不参与；
- `devlink` 相关命令（`devlink port show` 之类）在这个驱动上没有实现。

## 6. 与 swconfig 时代的对照

| 需求 | swconfig 写法 | DSA 写法 |
| --- | --- | --- |
| 看端口 | `swconfig dev switch0 show` | `ip -d link show` + `bridge link show` |
| 端口开关 | `swconfig ... set port:N enable 0/1` | `ip link set lan1 down/up` |
| VLAN | `swconfig ... vlan N set ports` | `bridge vlan add dev lanX vid N` |
| PVID | `swconfig ... set port:N pvid 1` | `bridge vlan add ... pvid` |
| 端口隔离 | `swconfig ... set port:N isolation 1` | `bridge link set dev lan1 isolated on` |
| 镜像 | `swconfig ... set port:N mirror 1` | `tc filter ... mirred mirror` |

记住一句话：**swconfig 是"一个私有工具箱"，DSA 是"把交换机伪装成一张网卡"**。后者能用生态里所有标准工具，但也继承了标准工具的语义限制（比如网桥才管 VLAN，网卡本身不管）。
