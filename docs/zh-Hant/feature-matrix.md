# DSA 全功能矩陣：架構支援什麼，MT7531 支援什麼

這張表把 **DSA 架構（`dsa_switch_ops`）定義的全部能力**逐項列出，對照 MT7531 驅動（`drivers/net/dsa/mt7530.c`）的實作狀態。判定依據是驅動是否註冊了對應回呼——**沒註冊回呼，架構就不會把請求送進晶片**。

## 狀態圖例

| 標記 | 含義 |
| --- | --- |
| ✅ | 驅動實作了回呼，指令**真下發到 MT7531 晶片** |
| ⚠️ | 指令能執行，但只在**軟體層**生效（netdev/核心橋接器），晶片不參與 |
| ❌ | 不支援，指令報錯（`Operation not supported` / `Invalid argument`）或架構直接拒絕 |

---

## 1. 標籤協定與晶片生命週期

| 功能 | DSA 架構回呼 | 使用者側入口 | MT7531 | 說明 |
| --- | --- | --- | --- | --- |
| 選擇標籤協定 | `get_tag_protocol` | （內部） | ✅ | 固定回傳 `DSA_TAG_PROTO_MTK`，4 位元組私有標頭 |
| 執行時切換標籤協定 | `change_tag_protocol` | （內部） | ❌ | 不能從 MTK tag 切到別的協定 |
| 連接標籤協定 | `connect_tag_protocol` | （內部） | ❌ | 用架構預設實作 |
| 晶片初始化 | `setup` | （probe 時） | ✅ | 建 VID 0、預設關學習、設 egress tag |
| 晶片銷毀 | `teardown` | （卸載時） | ✅ | |
| 掛起/恢復 | `suspend` / `resume` | 電源管理 | ⚠️ | 走架構通用流程，無晶片級特殊處理 |
| 切換主幹連接埠 | `port_change_conduit` | （內部） | ❌ | 單 conduit 設計，不能執行時換 master |

## 2. 連接埠與 PHY

| 功能 | DSA 架構回呼 | 使用者側入口 | MT7531 | 說明 |
| --- | --- | --- | --- | --- |
| 連接埠啟用/停用 | `port_enable` / `port_disable` | `ip link set up/down` | ✅ | 重建連接埠矩陣、PHY 上下電 |
| phylink 能力宣告 | `phylink_get_caps` | （內部） | ✅ | 宣告 10/100/1000 與 MII 類型 |
| 固定鏈路狀態 | `phylink_fixed_state` | （內部） | ❌ | 連接埠都接真實 PHY，不需要 fixed state |
| PHY 標誌 | `get_phy_flags` | （內部） | ❌ | 用 PHY 驅動預設 |
| 直接讀 PHY 暫存器 | `phy_read` | （內部/ethtool） | ❌ | 內建 GPHY 走獨立 PHY 驅動，不經過此回呼 |
| 直接寫 PHY 暫存器 | `phy_write` | （內部） | ❌ | 同上 |
| 改 MAC 位址 | `port_set_mac_address` | `ip link set address` | ⚠️ | 架構允許改 netdev MAC；無硬體回呼，晶片不做連接埠 MAC 過濾 |
| 改 MTU | `port_change_mtu` | `ip link set mtu` | ✅ | 寫 `MT7530_GMACCR` 的 jumbo 欄位 |
| MTU 上限 | `port_max_mtu` | （內部） | ✅ | 回傳 15338（`15K-14-4-4`） |
| EEE 能力 | `support_eee` | `ethtool --show-eee` | ✅ | |
| 設定 EEE | `set_mac_eee` | `ethtool --set-eee` | ✅ | 真下發 |
| 暫存器轉儲 | `get_regs_len` / `get_regs` | `ethtool -d` | ❌ | 驅動未實作，`ethtool -d` 報錯 |
| 上層裝置變更攔截 | `port_prechangeupper` | （內部） | ❌ | 用架構預設 |
| 預設 CPU 連接埠選擇 | `preferred_default_local_cpu_port` | （內部） | ❌ | DTS 固定 |

## 3. 統計與自我檢測

| 功能 | DSA 架構回呼 | 使用者側入口 | MT7531 | 說明 |
| --- | --- | --- | --- | --- |
| 統計項數量 | `get_sset_count` | （內部） | ✅ | |
| 標準 ethtool 統計 | `get_ethtool_stats` | `ethtool -S` | ⚠️ | 走下面的 RMON/MAC 專用回呼拼裝 |
| 字串表 | `get_strings` | （內部） | ✅ | |
| MAC 側統計 | `get_eth_mac_stats` | `ethtool -S` | ✅ | 單播/群播/廣播/位元組數 |
| RMON 統計 | `get_rmon_stats` | `ethtool -S` | ✅ | CRC、drop、undersize、jabber 等 |
| 控制層統計 | `get_eth_ctrl_stats` | `ethtool -S` | ✅ | |
| 通用 64 位元統計 | `get_stats64` | `ip -s link` | ✅ | |
| PHY 側統計 | `get_eth_phy_stats` / `get_ethtool_phy_stats` | `ethtool -S` | ❌ | 未實作 |
| 時間戳統計 | `get_ts_stats` | `ethtool -S` | ❌ | 無 PTP |
| PAUSE 訊框統計 | `get_pause_stats` | `ethtool -S` | ❌ | 未實作 |
| 硬體自我檢測 | `self_test` | `ethtool -t` | ❌ | 未實作 |
| DSCP→優先順序對應 | `port_add_dscp_prio` / `port_get_dscp_prio` / `port_del_dscp_prio` | `dcb` 等 | ❌ | 晶片有 QoS 暫存器但主線驅動未暴露 |

## 4. 橋接與 STP

| 功能 | DSA 架構回呼 | 使用者側入口 | MT7531 | 說明 |
| --- | --- | --- | --- | --- |
| 加入橋接器 | `port_bridge_join` | `ip link set master br0` | ✅ | 切 Port Matrix 模式、重建成員矩陣 |
| 離開橋接器 | `port_bridge_leave` | `ip link set nomaster` | ✅ | 恢復 VLAN-unaware 預設 |
| STP 連接埠狀態 | `port_stp_state_set` | `bridge link set state` | ✅ | 寫 `MT7530_SSP_P` 的 `FID_PST` |
| 多生成樹（MSTP）實例狀態 | `port_mst_state_set` | `bridge mst` | ❌ | 只支援單 STP，無 MSTI |
| 老化時間 | `set_ageing_time` | `ip link set br0 type bridge ageing_time` | ✅ | 全域寫 `MT753X_GERLCR` |
| 整連接埠快速老化 | `port_fast_age` | （內部/橋接器事件） | ✅ | |
| 按 VLAN 快速老化 | `port_vlan_fast_age` | （內部） | ❌ | 未實作 |
| 主機側泛流設定 | `port_set_host_flood` | （內部） | ❌ | 用 per-port flags 代替 |
| bridge flags 預檢 | `port_pre_bridge_flags` | `bridge link set` | ✅ | 白名單外的位元在此被拒 |
| bridge flags 執行 | `port_bridge_flags` | `bridge link set` | ✅ | 見第 9 節逐項 |

## 5. VLAN（802.1Q）

| 功能 | DSA 架構回呼 | 使用者側入口 | MT7531 | 說明 |
| --- | --- | --- | --- | --- |
| VLAN 過濾開關 | `port_vlan_filtering` | `ip link set br0 type bridge vlan_filtering` | ✅ | 開啟時強制連接埠+CPU 連接埠一起變 VLAN-aware |
| 加 VLAN 成員 | `port_vlan_add` | `bridge vlan add` | ✅ | 寫晶片 VLAN 表與 egress tag |
| 刪 VLAN 成員 | `port_vlan_del` | `bridge vlan del` | ✅ | 刪 PVID 時回落 VID 0 且只收 tagged |
| VLAN→MSTI 綁定 | `vlan_msti_set` | `bridge vlan global` | ❌ | 無 MSTP |
| 架構內部 802.1Q VLAN | `tag_8021q_vlan_add` / `tag_8021q_vlan_del` | （內部） | ❌ | 驅動用硬體 VLAN，不依賴 tag_8021q |

## 6. FDB（轉發資料庫）

| 功能 | DSA 架構回呼 | 使用者側入口 | MT7531 | 說明 |
| --- | --- | --- | --- | --- |
| 加靜態 FDB | `port_fdb_add` | `bridge fdb add` | ✅ | 寫 `STATIC_ENT`，表上限 2048 |
| 刪 FDB | `port_fdb_del` | `bridge fdb del` | ✅ | 寫 `STATIC_EMP` |
| 匯出 FDB | `port_fdb_dump` | `bridge fdb show` | ✅ | 用 `FDB_START/NEXT` 迭代 |
| LAG 上的 FDB 加 | `lag_fdb_add` | （內部） | ❌ | 無 LAG |
| LAG 上的 FDB 刪 | `lag_fdb_del` | （內部） | ❌ | 無 LAG |

## 7. MDB（群播資料庫）

| 功能 | DSA 架構回呼 | 使用者側入口 | MT7531 | 說明 |
| --- | --- | --- | --- | --- |
| 加群播成員 | `port_mdb_add` | `bridge mdb add` | ✅ | 讀改寫 `PORT_MAP_MASK`，多連接埠共享一條 |
| 刪群播成員 | `port_mdb_del` | `bridge mdb del` | ✅ | 位元圖空則 `STATIC_EMP` |

## 8. 連接埠鏡像

| 功能 | DSA 架構回呼 | 使用者側入口 | MT7531 | 說明 |
| --- | --- | --- | --- | --- |
| 加鏡像 | `port_mirror_add` | `tc filter ... mirred mirror` | ✅ | 入向 `PORT_RX_MIR`、出向 `PORT_TX_MIR` |
| 刪鏡像 | `port_mirror_del` | `tc filter del` | ✅ | 全拆時關全域鏡像啟用 |
| 多監控連接埠 | （架構允許，部分晶片支援） | 多條 tc 規則 | ❌ | **硬體只有一個 monitor port 欄位**，換目的報 `EEXIST` |

## 9. bridge flags 逐項（`bridge link set`）

這是最容易被忽略的一組：DSA 架構定義了很多 brport 標誌位元，但 MT7531 的 `port_pre_bridge_flags` 白名單只有 5 個。

| 標誌位元 | 指令 | MT7531 | 落在哪 |
| --- | --- | --- | --- |
| `BR_LEARNING` | `bridge link set ... learning on/off` | ✅ | `SA_DIS` |
| `BR_FLOOD` | `... flood on/off` | ✅ | `UNU_FFP` |
| `BR_MCAST_FLOOD` | `... mcast_flood on/off` | ✅ | `UNM_FFP` |
| `BR_BCAST_FLOOD` | `... bcast_flood on/off` | ✅ | `BC_FFP` |
| `BR_ISOLATED` | `... isolated on/off` | ✅ | 重建連接埠矩陣 |
| `BR_LOCKED`（802.1X 鎖定/MAB 基礎） | `... locked on` | ❌ | 白名單外，`-EINVAL` |
| `BR_MAB`（MAC 認證旁路） | `... mab on` | ❌ | `-EINVAL` |
| `BR_NEIGH_SUPPRESS` | `... neigh_suppress on` | ❌ | `-EINVAL` |
| `BR_HAIRPIN` | `... hairpin on` | ❌ | `-EINVAL` |
| `BR_ROOT_BLOCK` | `... root_block on` | ❌ | `-EINVAL` |
| `BR_BPDU_GUARD` | `... bpdu_guard on` | ❌ | `-EINVAL` |
| `BR_MROUTER` | `... mrouter on` | ❌ | `-EINVAL` |
| `BR_PROXYARP` / `PROXYARP_WIFI` | `... proxyarp on` | ❌ | `-EINVAL` |

## 10. LAG（鏈路聚合）

| 功能 | DSA 架構回呼 | 使用者側入口 | MT7531 | 說明 |
| --- | --- | --- | --- | --- |
| 加入聚合群組 | `port_lag_join` | `ip link set master bond0` | ❌ | 未實作 |
| 離開聚合群組 | `port_lag_leave` | （內部） | ❌ | 未实作 |
| 聚合狀態變更 | `port_lag_change` | （內部） | ❌ | 未實作 |

軟體 bond 仍可建（⚠️），但交換器不做硬體雜湊，兩個連接埠不疊加吞吐。

## 11. HSR / PRP（高可用無縫備援）

| 功能 | DSA 架構回呼 | 使用者側入口 | MT7531 | 說明 |
| --- | --- | --- | --- | --- |
| 加入 HSR | `port_hsr_join` | `ip link add hsr0 type hsr` | ❌ | 未實作 |
| 離開 HSR | `port_hsr_leave` | （內部） | ❌ | 未實作 |

## 12. MRP（媒體備援協定）

| 功能 | DSA 架構回呼 | 使用者側入口 | MT7531 | 說明 |
| --- | --- | --- | --- | --- |
| MRP 實例增刪 | `port_mrp_add` / `port_mrp_del` | `bridge mrp` | ❌ | 未實作 |
| MRP ring 角色增刪 | `port_mrp_add_ring_role` / `port_mrp_del_ring_role` | `bridge mrp` | ❌ | 未實作 |

## 13. TC 整合：ACL、限速、QoS

| 功能 | DSA 架構回呼 | 使用者側入口 | MT7531 | 說明 |
| --- | --- | --- | --- | --- |
| flower 規則新增 | `cls_flower_add` | `tc filter add ... flower` | ❌ | 硬體 ACL 不可用 |
| flower 規則刪除 | `cls_flower_del` | `tc filter del` | ❌ | |
| flower 規則統計 | `cls_flower_stats` | `tc -s filter show` | ❌ | |
| 硬體限速（policer） | `port_policer_add` / `port_policer_del` | `tc ... police` | ❌ | 晶片有 per-port 限速暫存器，驅動未暴露 |
| 通用 tc 卸載 | `port_setup_tc` | 各類 `tc qdisc/filter` | ❌ | 未實作 |
| RXNFC 流分類規則 | `get_rxnfc` / `set_rxnfc` | `ethtool -N/-n` | ❌ | 未實作 |

所有 `tc` 規則退化為軟體處理（⚠️），消耗 CPU 且吞吐受 netdev 路徑限制。

## 14. PTP（精確時間協定 / 1588）

| 功能 | DSA 架構回呼 | 使用者側入口 | MT7531 | 說明 |
| --- | --- | --- | --- | --- |
| 硬體時間戳設定讀取 | `port_hwtstamp_get` | `ethtool -T` | ❌ | 無 PHC |
| 硬體時間戳設定 | `port_hwtstamp_set` | `hwstamp_ctl` | ❌ | |
| 發送打時間戳 | `port_txtstamp` | （內部） | ❌ | |
| 接收打時間戳 | `port_rxtstamp` | （內部） | ❌ | |

## 15. devlink

| 功能 | DSA 架構回呼 | 使用者側入口 | MT7531 | 說明 |
| --- | --- | --- | --- | --- |
| 裝置資訊 | `devlink_info_get` | `devlink dev info` | ❌ | 未註冊 devlink 實例 |
| 參數讀寫 | `devlink_param_get` / `devlink_param_set` | `devlink param` | ❌ | |
| 共享緩衝池 | `devlink_sb_*` 系列 | `devlink sb` | ❌ | |
| 暫存器 region 快照 | （devlink region API） | `devlink region` | ❌ | 未註冊任何 region |

## 16. 多晶片級聯（cross-chip）

| 功能 | DSA 架構回呼 | MT7531 | 說明 |
| --- | --- | --- | --- |
| 跨晶片橋接加入/離開 | `crosschip_bridge_join` / `crosschip_bridge_leave` | ❌ | N30 PRO 只有一顆交換器，用不到 |
| 跨晶片 LAG | `crosschip_lag_join` / `crosschip_lag_leave` / `crosschip_lag_change` | ❌ | 且本驅動不支援 LAG |
| 主幹連接埠狀態追蹤 | `conduit_state_change` | ⚠️ | 架構預設行為，無晶片級動作 |

---

## 17. 不支援項的替代方案

| 需求 | 現狀 | 可行替代 |
| --- | --- | --- |
| 連接埠硬體限速 | ❌ | 軟體 `tc police`（吃 CPU）；或改驅動寫 MT7531 ingress rate 暫存器 |
| 802.1X 連接埠認證 | ❌（無 locked/MAB） | 在主機側用 `hostapd` 認證，認證後再允許橋接連接埠，交換器不做硬體鎖定 |
| 鏈路聚合 | ❌ | 軟體 bond（active-backup 模式最穩，不依賴硬體雜湊） |
| ACL 過濾 | ❌ | `tc flower` 軟體規則；或在 nftables 裡對橋接連接埠做過濾 |
| 多生成樹 | ❌ | 單 STP 足夠；多實例需求用 VLAN 手動劃分拓撲 |
| 暫存器級除錯 | ❌（無 ethtool -d/devlink region） | 直接 MDIO 讀晶片（C22 位址常見 0x1f），或用配套的 `mtk-switch-dsa` 工具 |
| DSCP QoS | ❌ | 軟體 `tc drr/htb`；改驅動可對應到晶片每連接埠 8 佇列 |
| 雙監控連接埠鏡像 | ❌ | 鏡像到一個連接埠，再用軟體橋接器複製第二份 |

## 18. 一條指令自我檢查目前板子的能力

```sh
# 驅動名與版本
ethtool -i lan1
# 實際能用的統計項（能列出的就是已實作的）
ethtool -S lan1 | awk -F: '{print $1}'
# 試一個不支援的標誌，看驅動拒絕方式
bridge link set dev lan1 locked on 2>&1
# 試 devlink（無輸出即未註冊）
devlink dev show
# 試暫存器轉儲（報錯即未實作）
ethtool -d lan1 2>&1
```

判定原則：**同一條指令在不同核心版本上結果可能不同**。本矩陣對應 Linux 主線口徑；廠商 BSP（如 `files-5.4` 下的 phylib 版 `mt753x`）連 DSA 都不是，能力面完全不同，不要混用。
