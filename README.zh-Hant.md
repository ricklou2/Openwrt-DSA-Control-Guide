# MT7531 DSA 控制指南（以 Netcore N30 PRO 為例）

[English](README.md) · [简体中文](README.zh-Hans.md) · **繁體中文**

一份寫給嵌入式 Linux 網路除錯者的實作手冊：**在 DSA 架構下，如何用標準 Linux 工具（`ip` / `bridge` / `ethtool` / `tc`）控制 MT7531 交換器的各項功能**。每條指令都附上參數說明、可直接貼上的範例與預期輸出，並標註驅動層級的限制與雷。

## 為什麼是 DSA，不是 swconfig

MT7531 在舊版韌體（OpenWrt 18.06/19.07 時代、`mt753x` phylib 驅動）裡用 `swconfig` 控制，靠的是廠商私有 ioctl。新核心（Linux 5.x 起，OpenWrt 21.02+）把它接進了 **DSA（Distributed Switch Architecture）**：交換器變成一個 `dsa_switch`，每個實體連接埠對應一個 `dsa_port`，核心把 VLAN、FDB、STP、鏡像這些請求轉譯成 switchdev 操作，由 `drivers/net/dsa/mt7530.c` 落到晶片暫存器。

這代表：

- 不再有 `swconfig` 那種「一個工具全包」的入口，功能被拆到 `bridge`、`ip`、`ethtool`、`tc` 的各個子指令；
- 能不能做，完全取決於驅動的 `dsa_switch_ops` 暴露了哪些回呼——指令回 `Operation not supported`，多半就是功能沒實作；
- 連接埠名稱不再固定為 `eth0/eth1`，而是由 DTS 的 `label` 決定（N30 PRO 上是 `lan1`–`lan3` 加上 `wan`）。

## 目標板：Netcore N30 PRO

| 項目 | 規格 |
| --- | --- |
| SoC | MediaTek MT7981B，2×Cortex-A53 @1.3GHz |
| 交換器 | MediaTek **MT7531**（7 連接埠編號空間，5 個內建 GPHY） |
| 乙太網路 | 3×1GbE LAN（在 MT7531 後面）+ 1×1GbE WAN（走 SoC 側 MAC/PHY） |
| 快閃記憶體 | ESMT F50L1G41LB 128MiB NAND |
| 記憶體 | ESMT M15T2G16128A DDR3 256MB |
| 無線網路 | MT7981B 內建 2.4G + 5G，AX3000 |

同平台的 netis NX31 是很好的參考：它的 3 個 LAN 連接埠由 MT7531AE 提供，WAN 則走 SoC 內部 PHY，gmac0 透過 `2500base-x` + `fixed-link 2500/full` 接到交換器。**N30 PRO 的 WAN 同樣不在交換器上**——這直接決定了哪些連接埠能接受 `bridge vlan` 操作、哪些不行。

連接埠命名可能因批次/韌體而異，連上機器後第一件事永遠是 `ip -d link show`，見 `docs/zh-Hant/command-reference.md` 第 1 章。

## 目錄結構

```
Openwrt-DSA-Control-Guide/
├── README.md
├── LICENSE
├── .gitignore
└── docs/zh-Hant/
    ├── overview.md            # DSA 模型、MT7531 能力邊界、N30 PRO 拓撲
    ├── command-reference.md   # 13 章實作：指令 + 參數 + 範例 + 雷
    └── feature-matrix.md      # DSA 全功能矩陣：架構能力 vs MT7531 支援
```

## 快速開始

```sh
# 1. 看拓撲：哪些是 DSA 使用者連接埠、哪個是 CPU 連接埠（conduit）
ip -d link show

# 2. 確認驅動是 mt7530
ethtool -i lan1

# 3. 把三個 LAN 連接埠掛到橋接器，IP 設在橋上（DSA 使用者連接埠不能設 IP）
ip link add br0 type bridge
ip link set lan1 master br0
ip link set lan2 master br0
ip link set lan3 master br0
ip link set br0 up
ip addr add 192.168.1.1/24 dev br0

# 4. 看交換器轉發的 FDB 表項
bridge fdb show dev lan1

# 5. 看硬體 MIB 計數器
ethtool -S lan1
```

## 能力清單（來自主線 `mt7530_dsa_ops`）

| 功能 | 支援 | 使用者側入口 |
| --- | --- | --- |
| 連接埠開/關 | 是 | `ip link set` |
| 速率/雙工/自動協商 | 是（PHY 側） | `ethtool -s` |
| MTU（最高 15338） | 是 | `ip link set mtu` |
| MAC 位址 | 是 | `ip link set address` |
| VLAN 過濾與成員表 | 是 | `bridge vlan` |
| FDB（靜態表項/老化/匯出） | 是 | `bridge fdb` |
| MDB（群播成員） | 是 | `bridge mdb` |
| STP 連接埠狀態 | 是 | `bridge link set state` |
| bridge flags（學習/泛流/隔離等） | 5 項 | `bridge link set` |
| 連接埠鏡像 | 是，但**只支援一個監控連接埠** | `tc ... mirred` |
| EEE | 是 | `ethtool --set-eee` |
| 硬體統計（MIB/RMON） | 是 | `ethtool -S` |
| LAG / 鏈路聚合 | **否** | 無 `port_lag_join` |
| tc QoS 硬體卸載 | **否** | 無 `port_setup_tc` |
| 硬體 ACL | **否** | 無 |

表格只列常見項目。**DSA 架構的完整回呼（含 LAG、HSR、MRP、PTP、devlink、flower ACL、policer、MSTP、locked/MAB 等）對照 MT7531 的檢查結果**，見 `docs/zh-Hant/feature-matrix.md`：16 大功能域，逐項標 ✅ 下發硬體 / ⚠️ 僅軟體 / ❌ 不支援。

## 指令來源與免責聲明

- 驅動行為以主線 Linux 的 `drivers/net/dsa/mt7530.c` / `mt7530.h` 為準（`MT7530_NUM_PORTS 7`、`MT7530_NUM_PHYS 5`、`MT7530_NUM_FDB_RECORDS 2048`、`MT7530_MAX_MTU 15338`）；
- 硬體規格以 TechInfoDepot 的 Netcore N30PRO 條目與同平台 NX31 的 OpenWrt 提交為準；
- 範例輸出僅供示意，具體數值（連接埠號、PHY 位址、計數值）在你的板子上必然不同——**以實機即時輸出為準**；
- 變更橋接器、VLAN 或啟用鏡像會短暫中斷轉發，生產環境請安排在維護視窗操作。

## 授權

MIT，見 `LICENSE`。

---

## Donate

**English:** If you would like to donate to me:

**简体中文：** 如果你想捐赠支持我：

**繁體中文：** 如果你想捐贈支持我：

- USDT (BEP20): `0xf411865df639a6c39ba628856c4b193a3f7779a0`
- USDT (TRC20): `TCcHxQaE9As3a2nUBPYXXgue4HsPeHot8s`
- USDT (ERC20): `0xf411865df639a6c39ba628856c4b193a3f7779a0`
- HKD (FPS): Bank `930 EPAYLINKS TECHNOLOGY CO., LIMITED`; Account `ricklou2@outlook.com`
