# MT7531 DSA 命令参考（N30 PRO 实机口径）

约定：`lan1`/`lan2`/`lan3` 为 MT7531 的三个用户口，`wan` 为 SoC 侧网口（不在交换机上）。若你的板子端口命名不同，全文替换即可；硬件端口号与名字的对应关系在第 1 章查。

每条命令给三样东西：**语法**、**能直接粘贴的例子**、**预期输出/坑**。

---

## 1. 先看清拓扑

### 1.1 列出所有网络接口及 DSA 属性

```sh
ip -d link show
```

关键看两行：

```
2: lan1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 ...
    dsa master eth0
    dsa slave
```

- `dsa master eth0`：这个用户口的主干口是 `eth0`（conduit）。所有帧从 `lan1` 进、加 4 字节 MTK tag、走 `eth0` 出 SoC。
- `dsa slave`：标记它是 DSA 用户口，**不是普通网卡**。
- 没有 `dsa` 字样的 `wan`：直连 SoC MAC，跟交换机无关。

只看用户口：

```sh
ip -d link show | awk '/dsa slave/{print prev} {prev=$0}'
```

### 1.2 确认驱动与芯片

```sh
ethtool -i lan1
```

```
driver: mt7530
version: 6.6.63
firmware-version:
bus-info: mdio_bus/0-1f
```

`driver: mt7530` 说明走的是 DSA 驱动（`mt7530.c` 同时管 MT7530/MT7621/MT7531）。`bus-info` 里的 MDIO 地址（MT7531 常见 `0-1f`）就是芯片的 C22 地址。

```sh
dmesg | grep -i mt7530
```

```
[    2.310115] mt7530 mdio-bus:00: configuring for fixed/2500base-x link mode
[    2.317642] mt7530 mdio-bus:00: Link is Up - 2.5Gbps/Full - flow control rx/tx
[    2.334008] mt7530 mdio-bus:00: attached PHY driver [MediaTek MT7530 PHY] ...
```

### 1.3 查端口号与名字的对应

DSA 用户口的 `ifindex` 不是硬件端口号，别混。最可靠的办法是读 OF 节点：

```sh
for n in lan1 lan2 lan3; do
  printf "%s: reg=" "$n"
  cat /sys/class/net/$n/device/of_node/reg 2>/dev/null | od -An -tu4
done
```

输出形如 `lan1: reg=   0`、`lan2: reg= 1`、`lan3: reg= 2`（MT7531 端口 0/1/2）。若 `of_node` 不可读，退一步看 `dmesg` 里 `mt7530` 注册用户口的顺序，或用下面的 bridge 视图交叉验证。

```sh
bridge link show
```

```
3: lan1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 master br0 state forwarding priority 32 cost 2
4: lan2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 master br0 state forwarding priority 32 cost 2
```

`bridge link show` 只列已挂到网桥的口，`master br0` 与 `state` 是判断"这个口现在归谁管"的最快方式。

### 1.4 看出芯片里到底有什么（间接法）

驱动没有暴露寄存器文件，但 VLAN 表和 FDB 能反推：

```sh
bridge vlan show
bridge fdb show | head -20
```

若 `bridge vlan show` 只有 `br0` 一行、没有任何 `lanX` 条目，说明 VLAN 过滤还没开（见第 5 章），此时芯片里只有初始化时建的 VID 0 表项。

---

## 2. 端口开关、速率、双工、流控

### 2.1 开关端口

```sh
ip link set lan1 down     # 关端口：PHY 断电、链路 down、芯片里 port_disable
ip link set lan1 up       # 开端口：重新协商、port_enable
ip link show lan1
```

```
3: lan1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 state UP mode DEFAULT group default qlen 1000
    link/ether 00:11:22:33:44:55 brd ff:ff:ff:ff:ff:ff
```

坑：`down` 之后 `bridge link show` 仍会列出该口（网桥成员关系保留），但 `state` 变 `disabled`。驱动里 `port_disable` 会把端口矩阵清掉，`up` 时才按当前桥成员重建——所以**先挂桥再 up**，顺序反了会短暂不通。

### 2.2 看当前链路能力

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

MT7531 的内置 GPHY 只到 1000baseT，没有 2.5G——2.5G 只在 port5/6 的 SerDes 侧（N30 PRO 用于接 SoC）。

### 2.3 强制速率/双工（关自协商）

```sh
ethtool -s lan1 speed 100 duplex full autoneg off
ethtool lan1 | grep -E 'Speed|Duplex|Auto'
```

```
	Speed: 100Mb/s
	Duplex: Full
	Auto-negotiation: off
```

坑：对端必须也固定，否则半双工/丢包。改完建议 `ip link set lan1 down && ip link set lan1 up` 让 phylink 重新 resolve。

### 2.4 恢复自协商

```sh
ethtool -s lan1 autoneg on
```

### 2.5 流控（PAUSE 帧）

```sh
ethtool -a lan1          # 看
ethtool -A lan1 rx off tx off   # 关
ethtool -A lan1 rx on tx on     # 开
```

```
Pause parameters for lan1:
	Autonegotiate:	on
	RX:		on
	TX:		on
```

MT7531 的 pause 是 PHY 侧能力（`Supported pause frame use: Symmetric`），跟 SoC 侧的流控是两套，别只改一头。

### 2.6 EEE（节能以太网）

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

驱动实现了 `support_eee` / `set_mac_eee`，所以 EEE 是**真下发到芯片**的，不是软件假装。坑：某些 Realtek/廉价 PHY 对端开 EEE 后会间歇性丢包，排障第一步就是关掉它。

---

## 3. MTU 与巨型帧

### 3.1 改 MTU

```sh
ip link set lan1 mtu 9000
ip link show lan1 | head -1
```

```
3: lan1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9000 ...
```

驱动 `port_change_mtu` 会把 `MAX_RX_JUMBO` 与 `MAX_RX_PKT_LEN_JUMBO` 写进 `MT7530_GMACCR`，同时给端口设最大帧长。**上限是 `MT7530_MAX_MTU` = 15338 字节**（`15*1024 - ETH_HLEN(14) - ETH_FCS_LEN(4) - MTK_HDR_LEN(4)`）。

试超限：

```sh
ip link set lan1 mtu 16000
# RTNETLINK answers: Invalid argument
```

因为 `port_max_mtu` 返回 15338，`ip` 在用户态就会被拒。

### 3.2 全链路一致

巨型帧要所有环节都改：交换机用户口、桥、conduit、对端。

```sh
ip link set br0 mtu 9000
ip link set eth0 mtu 9000
ip link set lan1 mtu 9000 && ip link set lan2 mtu 9000 && ip link set lan3 mtu 9000
```

坑：桥的 MTU 取成员最小值，漏改一个口，整条路径还是 1500。用 `ping -M do -s 8972` 逐段验证（8972 + 8 ICMP + 20 IP = 9000）。

### 3.3 恢复

```sh
ip link set lan1 mtu 1500
```

MTU 改动会重置端口，转发中断几百毫秒。

---

## 4. MAC 地址

### 4.1 改用户口 MAC

```sh
ip link set lan1 address 02:11:22:33:44:01
ip link show lan1 | grep link/ether
```

```
    link/ether 02:11:22:33:44:01 brd ff:ff:ff:ff:ff:ff
```

DSA 用户口默认继承 conduit 的 MAC 或 DTS 里 `mac-address` 给的值。改 MAC 会同时影响 FDB 里以该地址为目的的学习行为，做抓包区分端口时常用这招。

### 4.2 改桥 MAC

```sh
ip link set br0 address 02:11:22:33:44:00
```

桥 MAC 决定桥自身发出的帧（STP BPDU、ARP 请求）的源地址，不影响交换机转发逻辑。

---

## 5. VLAN：过滤、成员表、PVID

MT7531 的 VLAN 是**每端口成员位图 + 每端口 PVID + egress tag 策略**三件套。DSA 把它们映射成 `bridge vlan` 的语法。

### 5.1 打开 VLAN 过滤（前提）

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

没开 `vlan_filtering` 时，`bridge vlan add` 只是软件记账，芯片里不会动。驱动在 `port_vlan_filtering(true)` 时会把该口和 CPU 口一起切成 VLAN-aware，并把 PVID 写进 `MT7530_PPBV1_P`。

### 5.2 加一个 VLAN 成员（tagged）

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

`100` 没有 `PVID`/`Egress Untagged` 标记，表示该口对 VID 100 收发都带 tag。

### 5.3 设 PVID 与 Untagged 出口

```sh
bridge vlan add dev lan1 vid 100 pvid
bridge vlan show dev lan1
```

```
port    vlan-id
lan1    100 PVID
        1
```

只写 `pvid` 时，出口是否 Untagged 取决于默认策略（`MT7530_VLAN_EG_CONSISTENT`）。要显式去标签：

```sh
bridge vlan add dev lan1 vid 100 pvid untagged
```

```
lan1    100 PVID Egress Untagged
```

注意：一个口只能有一个 PVID。再对 vid 200 加 `pvid`，100 的 PVID 标记会被摘掉。

### 5.4 删 VLAN

```sh
bridge vlan del dev lan1 vid 100
```

驱动行为（重要）：如果删的正好是该口 PVID，`port_vlan_del` 会把 PVID 还原成 `G0_PORT_VID_DEF`（0），并且**在 VLAN-aware 模式下把该口改成只接受 tagged 帧**（`MT7530_VLAN_ACC_TAGGED`）。结果是：这个口之后收到的不带 tag 的帧全丢。

正确做法是先给新 PVID，再删旧的：

```sh
bridge vlan add dev lan1 vid 200 pvid untagged
bridge vlan del dev lan1 vid 100
```

### 5.5 典型拓扑：三口隔离 + 一个共享 VLAN

```sh
# 开过滤
ip link set br0 type bridge vlan_filtering 1
# 清掉默认
bridge vlan del dev lan1 vid 1
bridge vlan del dev lan2 vid 1
bridge vlan del dev lan3 vid 1
# lan1 走 VLAN 10（untagged 入户），lan2/lan3 走 VLAN 20
bridge vlan add dev lan1 vid 10 pvid untagged
bridge vlan add dev lan2 vid 20 pvid untagged
bridge vlan add dev lan3 vid 20 pvid untagged
# CPU 口必须同时是这两个 VLAN 的成员，否则上不了 SoC
bridge vlan add dev eth0 vid 10
bridge vlan add dev eth0 vid 20
bridge vlan show
```

CPU 口那一行漏了，表现是"两口互相能 ping，但都 ping 不到网关"——因为帧到不了 SoC，`ethtool -S` 里 `rx_drop` 会涨。

### 5.6 看芯片侧是否真的生效

```sh
bridge -j vlan show | python3 -m json.tool | head -40
```

JSON 里 `pvid`、`flags` 字段能确认标记。再配合 `bridge fdb show` 看某 VID 下有没有学到地址，两者一致基本可判定表项已下发。

---

## 6. FDB：静态表项、老化、导出

表项上限 **2048**（`MT7530_NUM_FDB_RECORDS`），IVL 模式（每个 VID 独立学习）。dump 走 `MT7530_FDB_START/NEXT` 迭代。

### 6.1 看当前表

```sh
bridge fdb show dev lan1
```

```
00:11:22:33:44:55 vlan 1 master br0 permanent
aa:bb:cc:dd:ee:ff vlan 100 master br0
```

`permanent` 是静态项（`STATIC_ENT`），没有标记的是动态学习项。注意 dump 时驱动只返回 `port_mask & BIT(port)` 命中的条目，所以同一个 MAC 多口成员会在多个口各出现一次。

### 6.2 加静态项

```sh
bridge fdb add 00:11:22:33:44:55 dev lan1 vlan 100
bridge fdb show dev lan1 | grep 00:11:22
```

```
00:11:22:33:44:55 vlan 100 master br0 permanent
```

`bridge fdb add` 默认就是静态（permanent），等价于写 `STATIC_ENT`。要动态项加 `dynamic`：

```sh
bridge fdb add aa:bb:cc:dd:ee:01 dev lan2 vlan 100 dynamic
```

### 6.3 删静态项

```sh
bridge fdb del 00:11:22:33:44:55 dev lan1 vlan 100
```

驱动写 `STATIC_EMP` 清掉。坑：`bridge fdb del` 必须带 `dev`，不然内核不知道删哪个口的成员位。

### 6.4 老化时间

```sh
ip link set br0 type bridge ageing_time 3000   # 单位 1/100 秒 = 30 秒
bridge -j link show | grep ageing
```

默认 300 秒（30000）。驱动 `set_ageing_time` 直接写 `MT753X_GERLCR`，这是**全局**参数，改一次影响所有端口。

设 0 关老化（表项永不超时，2048 条填满后新地址学不进来）：

```sh
ip link set br0 type bridge ageing_time 0
```

### 6.5 手动刷掉某个口的学习结果

```sh
bridge fdb del 00:11:22:33:44:55 dev lan1    # 单条
bridge link set dev lan1 learning off        # 整口停止学习
```

`bridge link set ... learning off` 走 `port_bridge_flags` 的 `BR_LEARNING`，落 `SA_DIS` 寄存器位。这是排"MAC 漂移"最快的开关。

---

## 7. MDB：组播成员

### 7.1 加组播成员

```sh
bridge mdb add dev br0 port lan2 grp 239.1.1.1 permanent
bridge mdb show dev br0
```

```
dev br0 port lan2 grp 239.1.1.1 permanent
```

驱动 `port_mdb_add` 先按 MAC 读 `MT7530_ATRD` 的 `PORT_MAP_MASK`，把本口位或进去再写 `STATIC_ENT`——所以**同一个组播 MAC 在多个口时是位图共享一条表项**，不是多条。

### 7.2 删成员

```sh
bridge mdb del dev br0 port lan2 grp 239.1.1.1
```

位图清空后驱动回写 `STATIC_EMP`，表项释放。

### 7.3 与 IGMP/MLD snooping 的关系

```sh
ip link set br0 type bridge mcast_igmp_version 2
echo 1 > /sys/class/net/br0/bridge/multicast_snooping 2>/dev/null || \
  ip link set br0 type bridge mcast_snooping 1
```

内核 snooping 负责"听 IGMP 报文决定谁要"，决定之后通过 `port_mdb_add` 下发到芯片；`bridge mdb add` 是手工插一条，两者共用同一张表。别同时手工插又开 snooping 去删，会打架。

---

## 8. STP：端口状态

驱动把 `BR_STATE_*` 映射到 `MT7530_STP_*`，写进 `MT7530_SSP_P(port)` 的 `FID_PST(FID_BRIDGED)`。

| `bridge link set state` | 内核状态 | 芯片值 |
| --- | --- | --- |
| 0 | disabled | `MT7530_STP_DISABLED` |
| 1 | blocking | `MT7530_STP_BLOCKING` |
| 2 | listening / learning 共用 | `MT7530_STP_LISTENING`(1) / `LEARNING`(2) |
| 3 | forwarding | `MT7530_STP_FORWARDING` |

### 8.1 开 STP

```sh
ip link set br0 type bridge stp_state 1
bridge link show
```

```
3: lan1: ... master br0 state forwarding ...
```

`stp_state 1` 会启动内核 STP 状态机，端口先 listening，约 30 秒后 forwarding。

### 8.2 手工锁状态（调试用）

```sh
bridge link set dev lan1 state 3   # 强制 forwarding
bridge link set dev lan1 state 1   # 强制 blocking（等同拔线效果，但链路还在）
```

坑：手动设的状态会被 STP 状态机在下一个 tick 覆盖。要稳定生效，先把 `stp_state` 设 0（关 STP），再手工设状态。

### 8.3 关 STP

```sh
ip link set br0 type bridge stp_state 0
```

全部端口直接 forwarding，芯片 `FID_PST` 写 3。

---

## 9. bridge flags：学习、泛洪、隔离

驱动白名单只有五项：`BR_LEARNING`、`BR_FLOOD`、`BR_MCAST_FLOOD`、`BR_BCAST_FLOOD`、`BR_ISOLATED`。其它（比如 `BR_PORT_LOCKED`）`port_pre_bridge_flags` 直接返回 `-EINVAL`，命令报 `not supported`。

### 9.1 关单播泛洪

```sh
bridge link set dev lan1 flood off
bridge link show dev lan1
```

落 `MT753X_MFC` 的 `UNU_FFP(BIT(port))`。效果：未知单播不再从这个口出去，只走 FDB 命中的口。

### 9.2 关组播/广播泛洪

```sh
bridge link set dev lan1 mcast_flood off
bridge link set dev lan1 bcast_flood off
```

分别落 `UNM_FFP` / `BC_FFP`。关 `bcast_flood` 后 ARP 广播不出这个口，**该口上的设备会完全失联**（除非有静态 ARP/FDB），慎用。

### 9.3 端口隔离（同一桥内互不相通）

```sh
bridge link set dev lan2 isolated on
bridge link set dev lan3 isolated on
```

驱动 `mt7530_update_port_member` 重建端口矩阵：两个口都 `isolated` 时，互相的位从 `p->pm` 里摘掉，只剩 CPU 口。效果：

- lan2 ↔ lan3 不通（芯片级隔离，不经过 CPU）；
- lan2 → wan 通（走 CPU 口出去）。

这是"每个 LAN 口独立子网、但都能上网"的标准做法。

### 9.4 恢复

```sh
bridge link set dev lan2 isolated off
bridge link set dev lan1 flood on
```

### 9.5 一次性看清所有 flag

```sh
bridge -j link show | python3 -m json.tool
```

找 `"flags"` 数组，没有出现的项就是默认开。

---

## 10. 端口镜像

**硬限制：只支持一个监控口（monitor port）。** 驱动 `mt753x_port_mirror_add` 里，若全局 `MT753X_MIRROR_REG` 已使能且监控口与本次请求不一致，直接返回 `-EEXIST`；重复添加同一个源口也返回 `-EEXIST`。

### 10.1 把 lan1 的入向流量镜像到 lan2

```sh
tc qdisc add dev lan1 clsact
tc filter add dev lan1 ingress protocol all matchall action mirred egress mirror dev lan2
```

- `clsact`：给这个口挂一个"只有分类、没有队列"的 qdisc，是 `tc filter` 的挂载点；
- `matchall`：匹配所有帧；
- `mirred egress mirror dev lan2`：复制一份从 `lan2` 出去。DSA 把它翻译成 `PORT_RX_MIR` + 全局镜像寄存器设 `to_local_port = lan2`。

验证：

```sh
tc filter show dev lan1 ingress
bridge fdb show dev lan2 | wc -l      # 镜像口能看到源口的 MAC
```

### 10.2 同时镜像出向

```sh
tc filter add dev lan1 egress protocol all matchall action mirred egress mirror dev lan2
```

落 `PORT_TX_MIR`。入向和出向是两个独立位，可以只开一个。

### 10.3 换监控口（必须先拆）

```sh
tc filter del dev lan1 ingress
tc qdisc del dev lan1 clsact
tc qdisc add dev lan1 clsact
tc filter add dev lan1 ingress protocol all matchall action mirred egress mirror dev lan3
```

直接对已存在的镜像再加一条指向 lan3 的，会得到：

```
RTNETLINK answers: File exists
```

这是驱动 `-EEXIST`，不是 `tc` 的 bug。

### 10.4 多源单目的

```sh
for s in lan1 lan3; do
  tc qdisc add dev $s clsact
  tc filter add dev $s ingress protocol all matchall action mirred egress mirror dev lan2
done
```

合法：源口可以多个，目的口只能一个。

### 10.5 全拆

```sh
for s in lan1 lan2 lan3; do tc qdisc del dev $s clsact 2>/dev/null; done
```

拆完驱动会在 `mirror_rx`/`mirror_tx` 都归零时清 `MT753X_MIRROR_EN`。

坑：镜像口（lan2）自己也会收到正常流量，抓包时用 `tcpdump -i lan2 -p` 关混杂模式，再按源 MAC 过滤，否则会把镜像流和本口流混在一起。

---

## 11. 硬件统计

### 11.1 端口 MIB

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

字段来自 `MT7530_PORT_MIB_COUNTER` 那组寄存器（`mt7530_get_rmon_stats` / `get_eth_mac_stats` / `get_eth_ctrl_stats`）。排障重点看四个：

| 字段 | 含义 | 涨说明 |
| --- | --- | --- |
| `rx_crc_err` | 接收 CRC 错 | 线材/对端 PHY 问题 |
| `rx_drop` | 接收丢包 | 缓冲满或 VLAN 成员不匹配 |
| `tx_drop` | 发送丢包 | 出口拥塞或端口 down |
| `rx_filtering` | 被过滤 | VLAN/STP 拦了 |

### 11.2 通用计数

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

`ip -s` 是内核软件计数，`ethtool -S` 是芯片寄存器。两者对不上时，先怀疑 DSA tag 头（4 字节/帧）造成的字节数差异。

### 11.3 注意缓存

驱动用 `stats_work` 延迟读寄存器（`stats_lock` 保护缓存），所以 `ethtool -S` 的数**不是实时**的，间隔约 1 秒。高频轮询会读到同一个值，别误判成"没流量"。

### 11.4 清计数

MT7531 的 MIB 是只读累计寄存器，没有清零位。要归零只能重启芯片（重载驱动）或记基线做差：

```sh
ethtool -S lan1 | awk -F: '/rx_drop/{print $2}' > /tmp/base.txt
```

---

## 12. 明确不支持的功能

命令打出去会失败，或者"看起来成功但其实没下发"，这里一次说清，省得反复试。完整的 DSA 框架全量回调对照（含每项的回调名、报错方式、替代方案）见 `feature-matrix.md`。

### 12.1 链路聚合（LAG）

```sh
ip link add bond0 type bond mode 802.3ad
ip link set lan1 master bond0
```

软件 bond 能建起来，但驱动没有 `port_lag_join`，交换机**不做硬件聚合**。后果：两个口各自独立转发，bond 的哈希只决定从哪个 netdev 发包，吞吐不叠加，反而可能乱序。要真聚合，只能换支持 LAG 的交换机芯片。

### 12.2 tc 整形 / QoS 硬件卸载

```sh
tc qdisc add dev lan1 root tbf rate 100mbit burst 32k latency 10ms
```

命令能成功，但全部在软件层（`sch_tbf`），交换机不参与限速。真硬件限速 MT7531 有 per-port 的 ingress rate limiting 寄存器，但主线驱动没暴露，只能改驱动或直接写寄存器。

### 12.3 devlink

```sh
devlink port show
```

无输出或报 no device——驱动没注册 devlink 实例。

### 12.4 硬件 ACL / 流表

没有 `port_setup_tc` 的 `FLOW_BLOCK` 支持，`tc filter ... flower action drop` 只能软件丢包，芯片 ACL 表用不上。

### 12.5 端口镜像多目的

见第 10 章，硬件只有一个 monitor port 字段，做不到"一路镜像到两个口"。要双份只能把一个口再软件转发。

---

## 13. 排障清单

按顺序跑，能定位 80% 的"不通"。

```sh
# 1. 物理层
ethtool lan1 | grep -E 'Link detected|Speed|Duplex'

# 2. 端口是否被关
ip link show lan1 | head -1

# 3. 是否在桥里、状态如何
bridge link show dev lan1

# 4. VLAN 过滤是否开、成员对不对（尤其 CPU 口）
bridge vlan show

# 5. FDB 有没有学到对端
bridge fdb show dev lan1 | grep <对端MAC>

# 6. 芯片计数有没有丢包
ethtool -S lan1 | grep -E 'drop|crc|filtering'

# 7. 驱动有没有报错
dmesg | grep -iE 'mt7530|dsa' | tail -30

# 8. 镜像是否误开导致流量被复制走
tc filter show dev lan1 ingress
```

几个典型现象对应原因：

| 现象 | 最可能原因 | 验证 |
| --- | --- | --- |
| 两口互 ping 通，ping 网关不通 | CPU 口不在 VLAN 成员表 | `bridge vlan show` 看 conduit |
| 单口完全不收包 | PVID 被删后回落 0 且只收 tagged | `bridge vlan show dev lanX` |
| 广播不出某口 | `bcast_flood off` | `bridge -j link show` |
| 新设备 MAC 学不到 | `learning off` 或 ageing 0 表满 | `bridge link show`、`bridge fdb show \| wc -l` |
| 加第二个镜像目的报 File exists | 硬件只支持一个 monitor port | 拆掉重建 |
| 改 MTU 报 Invalid argument | 超过 15338 | `ip link show` 看 mtu |

---

## 附：一页速查

```sh
# 拓扑
ip -d link show; ethtool -i lan1; bridge link show

# 端口
ip link set lan1 up|down
ethtool -s lan1 speed 100 duplex full autoneg off
ethtool -a lan1; ethtool -A lan1 rx off tx off
ethtool --show-eee lan1; ethtool --set-eee lan1 eee off
ip link set lan1 mtu 9000            # 上限 15338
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

# 镜像（单一监控口）
tc qdisc add dev lan1 clsact
tc filter add dev lan1 ingress protocol all matchall action mirred egress mirror dev lan2
tc filter del dev lan1 ingress; tc qdisc del dev lan1 clsact

# 统计
ethtool -S lan1; ip -s link show lan1
```
