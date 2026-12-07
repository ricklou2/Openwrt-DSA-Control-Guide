# MT7531 DSA 控制指南（以 Netcore N30 PRO 为例）

[English](README.md) · **简体中文** · [繁體中文](README.zh-Hant.md)

一份写给嵌入式 Linux 网络调试者的实操手册：**在 DSA 框架下，如何用标准 Linux 工具（`ip` / `bridge` / `ethtool` / `tc`）控制 MT7531 交换机的各项功能**。每条命令都带参数说明、可直接粘贴的示例和预期输出，并标注驱动层面的限制与坑。

## 为什么是 DSA，不是 swconfig

MT7531 在老固件（OpenWrt 18.06/19.07 时代、`mt753x` phylib 驱动）里用 `swconfig` 控制，靠的是厂商私有 ioctl。新内核（Linux 5.x 起，OpenWrt 21.02+）把它接进了 **DSA（Distributed Switch Architecture）**：交换机变成一个 `dsa_switch`，每个物理口对应一个 `dsa_port`，内核把 VLAN、FDB、STP、镜像这些请求翻译成 switchdev 操作，由 `drivers/net/dsa/mt7530.c` 落到芯片寄存器。

这意味着：

- 不再有 `swconfig` 那种"一个工具包办一切"的入口，功能被拆分到 `bridge`、`ip`、`ethtool`、`tc` 各自的子命令里；
- 能做什么、不能做什么，完全取决于驱动 `dsa_switch_ops` 暴露了哪些回调——**命令打出去报 `Operation not supported`，多半是这个功能本就没实现**；
- 端口名字不再固定叫 `eth0/eth1`，而是由 DTS 的 `label` 决定（N30 PRO 上是 `lan1`~`lan3` 加 `wan`）。

## 目标板：Netcore N30 PRO

| 项目 | 规格 |
| --- | --- |
| SoC | MediaTek MT7981B，2×Cortex-A53 @1.3GHz |
| 交换机 | MediaTek **MT7531**（7 端口编号空间，5 个内置 GPHY） |
| 以太网 | 3×1GbE LAN（挂 MT7531）+ 1×1GbE WAN（走 SoC 侧 MAC/PHY） |
| Flash | ESMT F50L1G41LB 128MiB NAND |
| RAM | ESMT M15T2G16128A DDR3 256MB |
| 无线 | MT7981B 内置 2.4G + 5G，AX3000 |

同平台的 netis NX31 是很好的对照：3 个 LAN 由 MT7531AE 提供，WAN 直接用 SoC 内部 PHY，gmac0 以 `2500base-x` + `fixed-link 2500/full` 接到交换机。**N30 PRO 的 WAN 也不在交换机上**——这一点直接决定了"哪些口能用 `bridge vlan` 操作、哪些口不能"。

不同批次/固件的端口命名可能不同，接上手第一件事永远是 `ip -d link show`，见 `docs/zh-Hans/command-reference.md` 第 1 章。

## 目录结构

```
Openwrt-DSA-Control-Guide/
├── README.md
├── LICENSE
├── .gitignore
└── docs/zh-Hans/
    ├── overview.md              # DSA 模型、MT7531 能力边界、N30 PRO 拓扑
    ├── command-reference.md     # 13 章功能实操：命令 + 参数 + 示例 + 坑
    └── feature-matrix.md        # DSA 全功能矩阵：框架能力逐项对照 MT7531 支持/不支持
```

## 快速开始

```sh
# 1. 看清拓扑：哪些口是 DSA 用户口，哪个是 CPU 口（conduit）
ip -d link show

# 2. 确认驱动确实是 mt7530
ethtool -i lan1

# 3. 把三个 LAN 口挂到网桥，网桥配 IP（DSA 用户口本身不能配 IP）
ip link add br0 type bridge
ip link set lan1 master br0
ip link set lan2 master br0
ip link set lan3 master br0
ip link set br0 up
ip addr add 192.168.1.1/24 dev br0

# 4. 看交换机转发出去的 FDB
bridge fdb show dev lan1

# 5. 看硬件 MIB 计数
ethtool -S lan1
```

## 能力清单（来自主线 `mt7530_dsa_ops`）

| 功能 | 是否支持 | 用户侧入口 |
| --- | --- | --- |
| 端口 up/down | 支持 | `ip link set` |
| 速率/双工/自协商 | 支持（PHY 侧） | `ethtool -s` |
| MTU（最大 15338） | 支持 | `ip link set mtu` |
| MAC 地址 | 支持 | `ip link set address` |
| VLAN 过滤与成员表 | 支持 | `bridge vlan` |
| FDB（静态表项/老化/导出） | 支持 | `bridge fdb` |
| MDB（组播成员） | 支持 | `bridge mdb` |
| STP 端口状态 | 支持 | `bridge link set state` |
| bridge flags（learning/flood/isolated 等） | 支持 5 项 | `bridge link set` |
| 端口镜像 | 支持，但**只能一个监控口** | `tc ... mirred` |
| EEE | 支持 | `ethtool --set-eee` |
| 硬件统计（MIB/RMON） | 支持 | `ethtool -S` |
| LAG / 链路聚合 | **不支持** | 无 `port_lag_join` |
| tc QoS 硬件卸载 | **不支持** | 无 `port_setup_tc` |
| 硬件 ACL | **不支持** | 无 |

上表只列常用项。**DSA 框架定义的全部回调（含 LAG、HSR、MRP、PTP、devlink、flower ACL、policer、MSTP、locked/MAB 等）与 MT7531 的逐项对照**，见 `docs/zh-Hans/feature-matrix.md`，共 16 个功能域、逐项标注 ✅ 硬件下发 / ⚠️ 仅软件生效 / ❌ 不支持。

## 命令来源与免责

- 驱动行为依据 Linux 主线 `drivers/net/dsa/mt7530.c` / `mt7530.h`（`MT7530_NUM_PORTS 7`、`MT7530_NUM_PHYS 5`、`MT7530_NUM_FDB_RECORDS 2048`、`MT7530_MAX_MTU 15338`）；
- 硬件参数依据 TechInfoDepot 的 Netcore N30PRO 条目与同平台 NX31 的 OpenWrt 提交；
- 示例输出为格式示意，具体数值（端口号、PHY 地址、计数器值）与你手上的板子必然不同，**以实机输出为准**；
- 涉及改桥、改 VLAN、开镜像的操作会短暂中断转发，生产环境请安排在维护窗口。

## 许可

MIT，见 `LICENSE`。

---

## Donate

**English:** If you would like to donate to me:

**简体中文：** 如果你想捐赠支持我：

**繁體中文：** 如果你想捐贈支持我：

- USDT (BEP20): `0xf411865df639a6c39ba628856c4b193a3f7779a0`
- USDT (TRC20): `TCcHxQaE9As3a2nUBPYXXgue4HsPeHot8s`
- USDT (ERC20): `0xf411865df639a6c39ba628856c4b193a3f7779a0`
- HKD (FPS): Bank `930 EPAYLINKS TECHNOLOGY CO., LIMITED`; Account `ricklou2@outlook.com`
