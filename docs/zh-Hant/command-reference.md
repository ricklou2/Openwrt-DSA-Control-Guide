# MT7531 DSA 指令參考（N30 PRO 實機口徑）

約定：`lan1`/`lan2`/`lan3` 為 MT7531 的三個使用者連接埠，`wan` 為 SoC 側網路連接埠（不在交換器上）。若你的板子連接埠命名不同，全文取代即可；硬體連接埠號與名稱的對應關係在第 1 章查。

每條指令給三樣東西：**語法**、**能直接貼上的範例**、**預期輸出/雷**。

---

## 1. 先看清楚拓撲

### 1.1 列出所有網路介面及 DSA 屬性

```sh
ip -d link show
```

關鍵看兩行：

```
2: lan1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 ...
    dsa master eth0
    dsa slave
```

- `dsa master eth0`：這個使用者連接埠的主幹連接埠是 `eth0`（conduit）。所有訊框從 `lan1` 進、加 4 位元組 MTK tag、走 `eth0` 出 SoC。
- `dsa slave`：標示它是 DSA 使用者連接埠，**不是普通網路卡**。
- 沒有 `dsa` 字樣的 `wan`：直連 SoC MAC，跟交換器無關。

只看使用者連接埠：

```sh
ip -d link show | awk '/dsa slave/{print prev} {prev=$0}'
```

### 1.2 確認驅動與晶片

```sh
ethtool -i lan1
```

```
driver: mt7530
version: 6.6.63
firmware-version:
bus-info: mdio_bus/0-1f
```

`driver: mt7530` 說明走的是 DSA 驅動（`mt7530.c` 同時管 MT7530/MT7621/MT7531）。`bus-info` 裡的 MDIO 位址（MT7531 常見 `0-1f`）就是晶片的 C22 位址。

```sh
dmesg | grep -i mt7530
```

```
[    2.310115] mt7530 mdio-bus:00: configuring for fixed/2500base-x link mode
[    2.317642] mt7530 mdio-bus:00: Link is Up - 2.5Gbps/Full - flow control rx/tx
[    2.334008] mt7530 mdio-bus:00: attached PHY driver [MediaTek MT7530 PHY] ...
```

### 1.3 查連接埠號與名稱的對應

DSA 使用者連接埠的 `ifindex` 不是硬體連接埠號，別混。最可靠的辦法是讀 OF 節點：

```sh
for n in lan1 lan2 lan3; do
  printf "%s: reg=" "$n"
  cat /sys/class/net/$n/device/of_node/reg 2>/dev/null | od -An -tu4
done
```

輸出形如 `lan1: reg=   0`、`lan2: reg= 1`、`lan3: reg= 2`（MT7531 連接埠 0/1/2）。若 `of_node` 不可讀，退一步看 `dmesg` 裡 `mt7530` 註冊使用者連接埠的順序，或用下面的橋接器視圖交叉驗證。

```sh
bridge link show
```

```
3: lan1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 master br0 state forwarding priority 32 cost 2
4: lan2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 master br0 state forwarding priority 32 cost 2
```

`bridge link show` 只列已掛到橋接器的連接埠，`master br0` 與 `state` 是判斷「這個連接埠現在歸誰管」的最快方式。

### 1.4 看出晶片裡到底有什麼（間接法）

驅動沒有暴露暫存器檔案，但 VLAN 表和 FDB 能反推：

```sh
bridge vlan show
bridge fdb show | head -20
```

若 `bridge vlan show` 只有 `br0` 一行、沒有任何 `lanX` 條目，說明 VLAN 過濾還沒開（見第 5 章），此時晶片裡只有初始化時建的 VID 0 表項。

---

## 2. 連接埠開關、速率、雙工、流控

### 2.1 開關連接埠

```sh
ip link set lan1 down     # 關連接埠：PHY 斷電、鏈路 down、晶片裡 port_disable
ip link set lan1 up       # 開連接埠：重新協商、port_enable
ip link show lan1
```

```
3: lan1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 state UP mode DEFAULT group default qlen 1000
    link/ether 00:11:22:33:44:55 brd ff:ff:ff:ff:ff:ff
```

雷：`down` 之後 `bridge link show` 仍會列出該連接埠（橋接器成員關係保留），但 `state` 變 `disabled`。驅動裡 `port_disable` 會把連接埠矩陣清掉，`up` 時才按目前橋接器成員重建——所以**先掛橋接器再 up**，順序反了會短暫不通。

### 2.2 看目前鏈路能力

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

MT7531 的內建 GPHY 只到 1000baseT，沒有 2.5G——2.5G 只在 port5/6 的 SerDes 側（N30 PRO 用於接 SoC）。

### 2.3 強制速率/雙工（關自協商）

```sh
ethtool -s lan1 speed 100 duplex full autoneg off
ethtool lan1 | grep -E 'Speed|Duplex|Auto'
```

```
	Speed: 100Mb/s
	Duplex: Full
	Auto-negotiation: off
```

雷：對端必須也固定，否則半雙工/掉包。改完建議 `ip link set lan1 down && ip link set lan1 up` 讓 phylink 重新 resolve。

### 2.4 恢復自協商

```sh
ethtool -s lan1 autoneg on
```

### 2.5 流控（PAUSE 訊框）

```sh
ethtool -a lan1          # 看
ethtool -A lan1 rx off tx off   # 關
ethtool -A lan1 rx on tx on     # 開
```

```
Pause parameters for lan1:
	Autonegotiate:	on
	RX:		on
	TX:		on
```

MT7531 的 pause 是 PHY 側能力（`Supported pause frame use: Symmetric`），跟 SoC 側的流控是兩套，別只改一頭。

### 2.6 EEE（節能乙太網路）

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

驅動實作了 `support_eee` / `set_mac_eee`，所以 EEE 是**真下發到晶片**的，不是軟體假裝。雷：某些 Realtek/廉價 PHY 對端開 EEE 後會間歇性掉包，排障第一步就是關掉它。

---

## 3. MTU 與巨型訊框

### 3.1 改 MTU

```sh
ip link set lan1 mtu 9000
ip link show lan1 | head -1
```

```
3: lan1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9000 ...
```

驅動 `port_change_mtu` 會把 `MAX_RX_JUMBO` 與 `MAX_RX_PKT_LEN_JUMBO` 寫進 `MT7530_GMACCR`，同時給連接埠設最大訊框長。**上限是 `MT7530_MAX_MTU` = 15338 位元組**（`15*1024 - ETH_HLEN(14) - ETH_FCS_LEN(4) - MTK_HDR_LEN(4)`）。

試超限：

```sh
ip link set lan1 mtu 16000
# RTNETLINK answers: Invalid argument
```

因為 `port_max_mtu` 回傳 15338，`ip` 在使用者態就會被拒。

### 3.2 全鏈路一致

巨型訊框要所有環節都改：交換器使用者連接埠、橋接器、conduit、對端。

```sh
ip link set br0 mtu 9000
ip link set eth0 mtu 9000
ip link set lan1 mtu 9000 && ip link set lan2 mtu 9000 && ip link set lan3 mtu 9000
```

雷：橋接器的 MTU 取成員最小值，漏改一個連接埠，整條路徑還是 1500。用 `ping -M do -s 8972` 逐段驗證（8972 + 8 ICMP + 20 IP = 9000）。

### 3.3 恢復

```sh
ip link set lan1 mtu 1500
```

MTU 改動會重設連接埠，轉發中斷幾百毫秒。

---

## 4. MAC 位址

### 4.1 改使用者連接埠 MAC

```sh
ip link set lan1 address 02:11:22:33:44:01
ip link show lan1 | grep link/ether
```

```
    link/ether 02:11:22:33:44:01 brd ff:ff:ff:ff:ff:ff
```

DSA 使用者連接埠預設繼承 conduit 的 MAC 或 DTS 裡 `mac-address` 給的值。改 MAC 會同時影響 FDB 裡以該位址為目的的學習行為，做抓包區分連接埠時常用這招。

### 4.2 改橋接器 MAC

```sh
ip link set br0 address 02:11:22:33:44:00
```

橋接器 MAC 決定橋接器自身發出的訊框（STP BPDU、ARP 請求）的來源位址，不影響交換器轉發邏輯。

---

## 5. VLAN：過濾、成員表、PVID

MT7531 的 VLAN 是**每連接埠成員位元圖 + 每連接埠 PVID + egress tag 策略**三件套。DSA 把它們對應成 `bridge vlan` 的語法。

### 5.1 開啟 VLAN 過濾（前提）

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

沒開 `vlan_filtering` 時，`bridge vlan add` 只是軟體記帳，晶片裡不會動。驅動在 `port_vlan_filtering(true)` 時會把該連接埠和 CPU 連接埠一起切成 VLAN-aware，並把 PVID 寫進 `MT7530_PPBV1_P`。

### 5.2 加一個 VLAN 成員（tagged）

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

`100` 沒有 `PVID`/`Egress Untagged` 標記，表示該連接埠對 VID 100 收發都帶 tag。

### 5.3 設 PVID 與 Untagged 出口

```sh
bridge vlan add dev lan1 vid 100 pvid
bridge vlan show dev lan1
```

```
port    vlan-id
lan1    100 PVID
        1
```

只寫 `pvid` 時，出口是否 Untagged 取決於預設策略（`MT7530_VLAN_EG_CONSISTENT`）。要顯式去標籤：

```sh
bridge vlan add dev lan1 vid 100 pvid untagged
```

```
lan1    100 PVID Egress Untagged
```

注意：一個連接埠只能有一個 PVID。再對 vid 200 加 `pvid`，100 的 PVID 標記會被摘掉。

### 5.4 刪 VLAN

```sh
bridge vlan del dev lan1 vid 100
```

驅動行為（重要）：如果刪的正好是該連接埠 PVID，`port_vlan_del` 會把 PVID 還原成 `G0_PORT_VID_DEF`（0），並且**在 VLAN-aware 模式下把該連接埠改成只接受 tagged 訊框**（`MT7530_VLAN_ACC_TAGGED`）。結果是：這個連接埠之後收到的不帶 tag 的訊框全丟。

正確做法是先給新 PVID，再刪舊的：

```sh
bridge vlan add dev lan1 vid 200 pvid untagged
bridge vlan del dev lan1 vid 100
```

### 5.5 典型拓撲：三連接埠隔離 + 一個共享 VLAN

```sh
# 開過濾
ip link set br0 type bridge vlan_filtering 1
# 清掉預設
bridge vlan del dev lan1 vid 1
bridge vlan del dev lan2 vid 1
bridge vlan del dev lan3 vid 1
# lan1 走 VLAN 10（untagged 入戶），lan2/lan3 走 VLAN 20
bridge vlan add dev lan1 vid 10 pvid untagged
bridge vlan add dev lan2 vid 20 pvid untagged
bridge vlan add dev lan3 vid 20 pvid untagged
# CPU 連接埠必須同時是這兩個 VLAN 的成員，否則上不了 SoC
bridge vlan add dev eth0 vid 10
bridge vlan add dev eth0 vid 20
bridge vlan show
```

CPU 連接埠那一行漏了，表現是「兩連接埠互相能 ping，但都 ping 不到閘道」——因為訊框到不了 SoC，`ethtool -S` 裡 `rx_drop` 會漲。

### 5.6 看晶片側是否真的生效

```sh
bridge -j vlan show | python3 -m json.tool | head -40
```

JSON 裡 `pvid`、`flags` 欄位能確認標記。再配合 `bridge fdb show` 看某 VID 下有沒有學到位址，兩者一致基本可判定表項已下發。

---

## 6. FDB：靜態表項、老化、匯出

表項上限 **2048**（`MT7530_NUM_FDB_RECORDS`），IVL 模式（每個 VID 獨立學習）。dump 走 `MT7530_FDB_START/NEXT` 迭代。

### 6.1 看目前表

```sh
bridge fdb show dev lan1
```

```
00:11:22:33:44:55 vlan 1 master br0 permanent
aa:bb:cc:dd:ee:ff vlan 100 master br0
```

`permanent` 是靜態項（`STATIC_ENT`），沒有標記的是動態學習項。注意 dump 時驅動只回傳 `port_mask & BIT(port)` 命中的條目，所以同一個 MAC 多連接埠成員會在多個連接埠各出現一次。

### 6.2 加靜態項

```sh
bridge fdb add 00:11:22:33:44:55 dev lan1 vlan 100
bridge fdb show dev lan1 | grep 00:11:22
```

```
00:11:22:33:44:55 vlan 100 master br0 permanent
```

`bridge fdb add` 預設就是靜態（permanent），等價於寫 `STATIC_ENT`。要動態項加 `dynamic`：

```sh
bridge fdb add aa:bb:cc:dd:ee:01 dev lan2 vlan 100 dynamic
```

### 6.3 刪靜態項

```sh
bridge fdb del 00:11:22:33:44:55 dev lan1 vlan 100
```

驅動寫 `STATIC_EMP` 清掉。雷：`bridge fdb del` 必須帶 `dev`，不然核心不知道刪哪個連接埠的成員位元。

### 6.4 老化時間

```sh
ip link set br0 type bridge ageing_time 3000   # 單位 1/100 秒 = 30 秒
bridge -j link show | grep ageing
```

預設 300 秒（30000）。驅動 `set_ageing_time` 直接寫 `MT753X_GERLCR`，這是**全域**參數，改一次影響所有連接埠。

設 0 關老化（表項永不超時，2048 條填滿後新位址學不進來）：

```sh
ip link set br0 type bridge ageing_time 0
```

### 6.5 手動刷掉某個連接埠的學習結果

```sh
bridge fdb del 00:11:22:33:44:55 dev lan1    # 單條
bridge link set dev lan1 learning off        # 整連接埠停止學習
```

`bridge link set ... learning off` 走 `port_bridge_flags` 的 `BR_LEARNING`，落 `SA_DIS` 暫存器位元。這是排「MAC 漂移」最快的開關。

---

## 7. MDB：群播成員

### 7.1 加群播成員

```sh
bridge mdb add dev br0 port lan2 grp 239.1.1.1 permanent
bridge mdb show dev br0
```

```
dev br0 port lan2 grp 239.1.1.1 permanent
```

驅動 `port_mdb_add` 先按 MAC 讀 `MT7530_ATRD` 的 `PORT_MAP_MASK`，把本連接埠位元或進去再寫 `STATIC_ENT`——所以**同一個群播 MAC 在多連接埠時是位元圖共享一條表項**，不是多條。

### 7.2 刪成員

```sh
bridge mdb del dev br0 port lan2 grp 239.1.1.1
```

位元圖清空後驅動回寫 `STATIC_EMP`，表項釋放。

### 7.3 與 IGMP/MLD snooping 的關係

```sh
ip link set br0 type bridge mcast_igmp_version 2
echo 1 > /sys/class/net/br0/bridge/multicast_snooping 2>/dev/null || \
  ip link set br0 type bridge mcast_snooping 1
```

核心 snooping 負責「聽 IGMP 訊框決定誰要」，決定之後透過 `port_mdb_add` 下發到晶片；`bridge mdb add` 是手動插一條，兩者共用同一張表。別同時手動插又開 snooping 去刪，會打架。

---

## 8. STP：連接埠狀態

驅動把 `BR_STATE_*` 對應到 `MT7530_STP_*`，寫進 `MT7530_SSP_P(port)` 的 `FID_PST(FID_BRIDGED)`。

| `bridge link set state` | 核心狀態 | 晶片值 |
| --- | --- | --- |
| 0 | disabled | `MT7530_STP_DISABLED` |
| 1 | blocking | `MT7530_STP_BLOCKING` |
| 2 | listening / learning 共用 | `MT7530_STP_LISTENING`(1) / `LEARNING`(2) |
| 3 | forwarding | `MT7530_STP_FORWARDING` |

### 8.1 開 STP

```sh
ip link set br0 type bridge stp_state 1
bridge link show
```

```
3: lan1: ... master br0 state forwarding ...
```

`stp_state 1` 會啟動核心 STP 狀態機，連接埠先 listening，約 30 秒後 forwarding。

### 8.2 手動鎖狀態（除錯用）

```sh
bridge link set dev lan1 state 3   # 強制 forwarding
bridge link set dev lan1 state 1   # 強制 blocking（等同拔線效果，但鏈路還在）
```

雷：手動設的狀態會被 STP 狀態機在下一個 tick 覆蓋。要穩定生效，先把 `stp_state` 設 0（關 STP），再手動設狀態。

### 8.3 關 STP

```sh
ip link set br0 type bridge stp_state 0
```

所有連接埠直接 forwarding，晶片 `FID_PST` 寫 3。

---

## 9. bridge flags：學習、泛流、隔離

驅動白名單只有五項：`BR_LEARNING`、`BR_FLOOD`、`BR_MCAST_FLOOD`、`BR_BCAST_FLOOD`、`BR_ISOLATED`。其它（比如 `BR_PORT_LOCKED`）`port_pre_bridge_flags` 直接回傳 `-EINVAL`，指令報 `not supported`。

### 9.1 關單播泛流

```sh
bridge link set dev lan1 flood off
bridge link show dev lan1
```

落 `MT753X_MFC` 的 `UNU_FFP(BIT(port))`。效果：未知單播不再從這個連接埠出去，只走 FDB 命中的連接埠。

### 9.2 關群播/廣播泛流

```sh
bridge link set dev lan1 mcast_flood off
bridge link set dev lan1 bcast_flood off
```

分別落 `UNM_FFP` / `BC_FFP`。關 `bcast_flood` 後 ARP 廣播不出這個連接埠，**該連接埠上的裝置會完全失聯**（除非有靜態 ARP/FDB），慎用。

### 9.3 連接埠隔離（同一橋接器內互不相通）

```sh
bridge link set dev lan2 isolated on
bridge link set dev lan3 isolated on
```

驅動 `mt7530_update_port_member` 重建連接埠矩陣：兩個連接埠都 `isolated` 時，互相的位元從 `p->pm` 裡摘掉，只剩 CPU 連接埠。效果：

- lan2 ↔ lan3 不通（晶片級隔離，不經過 CPU）；
- lan2 → wan 通（走 CPU 連接埠出去）。

這是「每個 LAN 連接埠獨立子網路、但都能上網」的標準做法。

### 9.4 恢復

```sh
bridge link set dev lan2 isolated off
bridge link set dev lan1 flood on
```

### 9.5 一次看清所有 flag

```sh
bridge -j link show | python3 -m json.tool
```

找 `"flags"` 陣列，沒有出現的項就是預設開。

---

## 10. 連接埠鏡像

**硬限制：只支援一個監控連接埠（monitor port）。** 驅動 `mt753x_port_mirror_add` 裡，若全域 `MT753X_MIRROR_REG` 已啟用且監控連接埠與本次請求不一致，直接回傳 `-EEXIST`；重複新增同一個來源連接埠也回傳 `-EEXIST`。

### 10.1 把 lan1 的入向流量鏡像到 lan2

```sh
tc qdisc add dev lan1 clsact
tc filter add dev lan1 ingress protocol all matchall action mirred egress mirror dev lan2
```

- `clsact`：給這個連接埠掛一個「只有分類、沒有佇列」的 qdisc，是 `tc filter` 的掛載點；
- `matchall`：匹配所有訊框；
- `mirred egress mirror dev lan2`：複製一份從 `lan2` 出去。DSA 把它對應成 `PORT_RX_MIR` + 全域鏡像暫存器設 `to_local_port = lan2`。

驗證：

```sh
tc filter show dev lan1 ingress
bridge fdb show dev lan2 | wc -l      # 鏡像連接埠能看到來源連接埠的 MAC
```

### 10.2 同時鏡像出向

```sh
tc filter add dev lan1 egress protocol all matchall action mirred egress mirror dev lan2
```

落 `PORT_TX_MIR`。入向和出向是兩個獨立位元，可以只開一個。

### 10.3 換監控連接埠（必須先拆）

```sh
tc filter del dev lan1 ingress
tc qdisc del dev lan1 clsact
tc qdisc add dev lan1 clsact
tc filter add dev lan1 ingress protocol all matchall action mirred egress mirror dev lan3
```

直接對已存在的鏡像再加一條指向 lan3 的，會得到：

```
RTNETLINK answers: File exists
```

這是驅動 `-EEXIST`，不是 `tc` 的 bug。

### 10.4 多源單目的

```sh
for s in lan1 lan3; do
  tc qdisc add dev $s clsact
  tc filter add dev $s ingress protocol all matchall action mirred egress mirror dev lan2
done
```

合法：來源連接埠可以多個，目的連接埠只能一個。

### 10.5 全拆

```sh
for s in lan1 lan2 lan3; do tc qdisc del dev $s clsact 2>/dev/null; done
```

拆完驅動會在 `mirror_rx`/`mirror_tx` 都歸零時清 `MT753X_MIRROR_EN`。

雷：鏡像連接埠（lan2）自己也會收到正常流量，抓包時用 `tcpdump -i lan2 -p` 關混雜模式，再按來源 MAC 過濾，否則會把鏡像流和本連接埠流混在一起。

---

## 11. 硬體統計

### 11.1 連接埠 MIB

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

欄位來自 `MT7530_PORT_MIB_COUNTER` 那組暫存器（`mt7530_get_rmon_stats` / `get_eth_mac_stats` / `get_eth_ctrl_stats`）。排障重點看四個：

| 欄位 | 含義 | 漲說明 |
| --- | --- | --- |
| `rx_crc_err` | 接收 CRC 錯 | 線材/對端 PHY 問題 |
| `rx_drop` | 接收掉包 | 緩衝滿或 VLAN 成員不匹配 |
| `tx_drop` | 發送掉包 | 出口壅塞或連接埠 down |
| `rx_filtering` | 被過濾 | VLAN/STP 攔了 |

### 11.2 通用計數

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

`ip -s` 是核心軟體計數，`ethtool -S` 是晶片暫存器。兩者對不上時，先懷疑 DSA tag 標頭（4 位元組/訊框）造成的位元組數差異。

### 11.3 注意快取

驅動用 `stats_work` 延遲讀暫存器（`stats_lock` 保護快取），所以 `ethtool -S` 的數**不是即時**的，間隔約 1 秒。高頻輪詢會讀到同一個值，別誤判成「沒流量」。

### 11.4 清計數

MT7531 的 MIB 是唯讀累計暫存器，沒有清零位元。要歸零只能重啟晶片（重載驅動）或記基線做差：

```sh
ethtool -S lan1 | awk -F: '/rx_drop/{print $2}' > /tmp/base.txt
```

---

## 12. 明確不支援的功能

指令打出去會失敗，或者「看起來成功但其實沒下發」，這裡一次說清，省得反覆試。完整的 DSA 架構全量回呼對照（含每項的回呼名、報錯方式、替代方案）見 `feature-matrix.md`。

### 12.1 鏈路聚合（LAG）

```sh
ip link add bond0 type bond mode 802.3ad
ip link set lan1 master bond0
```

軟體 bond 能建起來，但驅動沒有 `port_lag_join`，交換器**不做硬體聚合**。後果：兩個連接埠各自獨立轉發，bond 的雜湊只決定從哪個 netdev 發包，吞吐不疊加，反而可能亂序。要真聚合，只能換支援 LAG 的交換器晶片。

### 12.2 tc 整形 / QoS 硬體卸載

```sh
tc qdisc add dev lan1 root tbf rate 100mbit burst 32k latency 10ms
```

指令能成功，但全部在軟體層（`sch_tbf`），交換器不參與限速。真硬體限速 MT7531 有 per-port 的 ingress rate limiting 暫存器，但主線驅動沒暴露，只能改驅動或直接寫暫存器。

### 12.3 devlink

```sh
devlink port show
```

無輸出或報 no device——驅動沒註冊 devlink 實例。

### 12.4 硬體 ACL / 流表

沒有 `port_setup_tc` 的 `FLOW_BLOCK` 支援，`tc filter ... flower action drop` 只能軟體掉包，晶片 ACL 表用不上。

### 12.5 連接埠鏡像多目的

見第 10 章，硬體只有一個 monitor port 欄位，做不到「一路鏡像到兩個連接埠」。要雙份只能把一個連接埠再軟體轉發。

---

## 13. 排障清單

按順序跑，能定位 80% 的「不通」。

```sh
# 1. 實體層
ethtool lan1 | grep -E 'Link detected|Speed|Duplex'

# 2. 連接埠是否被關
ip link show lan1 | head -1

# 3. 是否在橋接器裡、狀態如何
bridge link show dev lan1

# 4. VLAN 過濾是否開、成員對不對（尤其 CPU 連接埠）
bridge vlan show

# 5. FDB 有沒有學到對端
bridge fdb show dev lan1 | grep <對端MAC>

# 6. 晶片計數有沒有掉包
ethtool -S lan1 | grep -E 'drop|crc|filtering'

# 7. 驅動有沒有報錯
dmesg | grep -iE 'mt7530|dsa' | tail -30

# 8. 鏡像是否誤開導致流量被複製走
tc filter show dev lan1 ingress
```

幾個典型現象對應原因：

| 現象 | 最可能原因 | 驗證 |
| --- | --- | --- |
| 兩連接埠互 ping 通，ping 閘道不通 | CPU 連接埠不在 VLAN 成員表 | `bridge vlan show` 看 conduit |
| 單連接埠完全不收包 | PVID 被刪後回落 0 且只收 tagged | `bridge vlan show dev lanX` |
| 廣播不出某連接埠 | `bcast_flood off` | `bridge -j link show` |
| 新裝置 MAC 學不到 | `learning off` 或 ageing 0 表滿 | `bridge link show`、`bridge fdb show \| wc -l` |
| 加第二個鏡像目的報 File exists | 硬體只支援一個 monitor port | 拆掉重建 |
| 改 MTU 報 Invalid argument | 超過 15338 | `ip link show` 看 mtu |

---

## 附：一頁速查

```sh
# 拓撲
ip -d link show; ethtool -i lan1; bridge link show

# 連接埠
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

# 鏡像（單一監控連接埠）
tc qdisc add dev lan1 clsact
tc filter add dev lan1 ingress protocol all matchall action mirred egress mirror dev lan2
tc filter del dev lan1 ingress; tc qdisc del dev lan1 clsact

# 統計
ethtool -S lan1; ip -s link show lan1
```
