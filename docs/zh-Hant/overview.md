# 概覽：MT7531 在 DSA 架構下的模型與邊界

## 1. DSA 的三層結構

```
   應用層     br0 / VLAN / FDB / tc filter
              │  （標準 netlink 介面，誰都能用）
   架構層     DSA core：把請求轉譯成 switchdev 物件
              │  dsa_switch_ops 回呼
   驅動層     drivers/net/dsa/mt7530.c
              │  regmap 讀寫
   硬體層     MT7531（MT7530/MT7621/MT7531/MT7988/EN7581 共用一套驅動）
```

關鍵角色：

- **conduit（主幹連接埠 / master）**：SoC 側的乙太網路 MAC，N30 PRO 上是 `gmac0`（`2500base-x` + fixed-link 2500），對應 Linux 裡那個「真正有 MAC」的 netdev（通常叫 `eth0` 或 `wan`，取決於 DTS）。
- **CPU port**：交換器側連接 conduit 的連接埠，MT7530 系列通常是 port 6（`GMAC5`/`GMAC6` 視型號而定），使用者看不到它，但所有進出 SoC 的訊框都走它。
- **user port**：面板上的 RJ45，`lan1`/`lan2`/`lan3`，每個都是獨立 netdev，`ethtool -i` 顯示 `driver: mt7530`。
- **tag 協定**：`DSA_TAG_PROTO_MTK`，4 位元組私有標頭（`MTK_HDR_LEN 4`），標示訊框從哪個連接埠進出。這就是為什麼使用者連接埠的 MTU 上限比理論值少 22 位元組。

## 2. 連接埠編號空間

`MT7530_NUM_PORTS` 是 **7**，`MT7530_NUM_PHYS` 是 **5**：

| 連接埠號 | 類型 | 說明 |
| --- | --- | --- |
| 0–4 | 內建 GPHY | 面板 RJ45，MT7531 上就是那 4/5 個千兆連接埠 |
| 5 | GMAC5 / SerDes | 可作 SGMII/2500base-x，也可 mux 成 PHY（`p5_mode`） |
| 6 | GMAC6 / CPU | 接 SoC 的 conduit，DSA 的 CPU port |

DTS 裡 `reg = <N>` 決定使用者連接埠對應哪個硬體連接埠，`label` 決定 netdev 名稱。**驅動內部邏輯用連接埠號，你用名稱**——兩者的對應關係用第 1 章的指令查。

## 3. N30 PRO 的拓撲（推斷 + 驗證方法）

依據 TechInfoDepot 與同平台 NX31 的提交：

```
        ┌──────────────┐
  WAN ──┤ SoC 內部 PHY │── gmac? （不在交換器上）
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

由此得到三條硬結論：

1. **WAN 連接埠不能用交換器的 VLAN/FDB/鏡像指令**。它不在 MT7531 的連接埠表裡，`bridge vlan add dev wan` 只會作用在軟體橋接器，不會碰到晶片。
2. **LAN 連接埠的 VLAN 成員表必須包含 CPU port**，否則訊框進了交換器出不去 SoC——驅動在 `port_vlan_filtering` 開啟時會強制把連接埠和 CPU 連接埠一起切成 VLAN-aware。
3. **只有 3 個連接埠能被 `tc mirred` 當鏡像來源/目的**，`mirror->to_local_port` 只能取這幾個 user port 的編號。

驗證方法（不要信文件，信板子）：

```sh
ip -d link show | grep -A2 -E 'lan[0-9]|wan'
# 輸出裡 dsa 段會標 master，user port 的 "dsa" 行形如：
#     dsa master eth0

ls -l /sys/class/net/
# lan1 -> ../../devices/platform/soc/.../net/lan1
# 順著 symlink 能看出它掛在 mdio/mii 匯流排下，而 wan 掛在 gmac 下

ethtool -i lan1
# driver: mt7530
# version: 6.x
```

## 4. 驅動的預設狀態（上電即如此）

這些預設值決定了「什麼都不設定的時候，板子為什麼能當普通交換器用」：

| 項目 | 預設 | 程式位置 |
| --- | --- | --- |
| 所有連接埠學習 | **關閉**（`SA_DIS` 置位） | `mt7530_setup` |
| 使用者連接埠 PVID | 0（`G0_PORT_VID_DEF`） | `mt7530_setup` |
| egress tag | `MT7530_VLAN_EG_CONSISTENT` | `mt7530_setup` |
| VID 0 表項 | 建立，供 VLAN-unaware 橋接器使用 | `mt7530_setup_vlan0` |
| 鏡像本地連接埠 | 允許接收（`LOCAL_EN`） | `MT753X_AGC` |
| link-local 訊框 | trap 到 CPU（BPDU/802.1X PAE） | `mt753x_trap_frames` |

「預設關學習」是最容易踩的雷：**不掛橋接器、不設 `learning on` 時，交換器的 FDB 不會自己長表項**，看起來像「Hub 行為」。

## 5. 能力邊界：為什麼有些指令一定失敗

DSA 的能力不是無限的，它等於 `mt7530_dsa_ops` 裡列出的回呼。主線實作包含：

`get_sset_count`、`get_eth_mac_stats`、`get_rmon_stats`、`get_eth_ctrl_stats`、`get_stats64`、`set_ageing_time`、`port_enable/disable`、`port_change_mtu`、`port_max_mtu`、`port_stp_state_set`、`port_pre_bridge_flags`、`port_bridge_flags`、`port_bridge_join/leave`、`port_fast_age`、`port_fdb_add/del/dump`、`port_mdb_add/del`、`port_vlan_filtering`、`port_vlan_add/del`、`port_mirror_add/del`、`phylink_get_caps`、`support_eee`、`set_mac_eee`。

**沒有**：`port_lag_join/leave`、`port_setup_tc`、`port_devlink_*`、`port_hsr_*`、`port_txtstamp` 等。所以：

- `ip link add bond0 type bond` + 把 lan1/lan2 掛進去 → 軟體 bond 能運作，但**交換器不會做硬體聚合**，流量仍然一進一出走同一個連接埠；
- `tc qdisc add dev lan1 root ...` 的整形/排程全部在軟體層，交換器不參與；
- `devlink` 相關指令（`devlink port show` 之類）在這個驅動上沒有實作。

## 6. 與 swconfig 時代的對照

| 需求 | swconfig 寫法 | DSA 寫法 |
| --- | --- | --- |
| 看連接埠 | `swconfig dev switch0 show` | `ip -d link show` + `bridge link show` |
| 連接埠開關 | `swconfig ... set port:N enable 0/1` | `ip link set lan1 down/up` |
| VLAN | `swconfig ... vlan N set ports` | `bridge vlan add dev lanX vid N` |
| PVID | `swconfig ... set port:N pvid 1` | `bridge vlan add ... pvid` |
| 連接埠隔離 | `swconfig ... set port:N isolation 1` | `bridge link set dev lan1 isolated on` |
| 鏡像 | `swconfig ... set port:N mirror 1` | `tc filter ... mirred mirror` |

記住一句話：**swconfig 是「一個私有工具箱」，DSA 是「把交換器偽裝成一張網路卡」**。後者能用生態系裡所有標準工具，但也繼承了標準工具的語意限制（比如橋接器才管 VLAN，網路卡本身不管）。
