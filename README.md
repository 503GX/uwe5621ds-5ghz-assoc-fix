# UWE5621DS / UWE5622 (Marlin3E) 5 GHz 无法连接修复 — 关联时只发送 RSN IE

> 当贝 H5 / Transpeed 8K618-T（全志 H618）板载 UNISOC UWE5621DS（Marlin3E，chipid `0x56630001`）在 Armbian / Linux 下 **5 GHz 能扫描但 STA 永远连不上** 的根因、补丁与完整排查过程。
>
> Fix for **5 GHz STA association failure** on UNISOC **UWE5621DS / UWE5622 (Marlin3E, chipid `0x56630001`)** with the `sprdwl_ng` driver: the CP firmware builds a malformed VHT Capabilities IE (length `0x2c` instead of `0x0c`) when wpa_supplicant's full association IE blob is forwarded via `SET_IE`. Sending only the RSN IE fixes it. Full Chinese write-up below; English summary at the bottom.

---

## 一句话结论

**根因**：驱动把 wpa_supplicant 的整包关联 IE（RSN + Extended Capabilities + Supported Operating Classes，58 字节）经 `WIFI_CMD_SET_IE` 发给 CP 固件后，固件在生成 5 GHz assoc request 时把 **VHT Capabilities IE 长度写成了 `0x2c`（44，应为 `0x0c`=12）**，吞掉了后面的 RSN IE 和部分 OpClass IE，AP 因此返回 `status_code=1` 或 deauth `reason 13 (INVALID_IE)`。
**修复**：关联时只把 **RSN IE** 通过 `SET_IE` 发给固件；扫描时跳过 probe request 的 `SET_IE`。改一处 `unisocwifi/cfg80211.c`，重新编译 `sprdwl_ng.ko` 并重启即可。修复后 `503_5Gggg` 5 GHz ch157/5785 MHz 关联成功、VHT80 2x2 780 Mbps。

---

## 适用症状（命中任意一条就来对地方了）

- 2.4 GHz 正常，**5 GHz 扫描正常**（能看到 SSID、信号强度正常），但 STA 连接 5 GHz 必失败；
- 连路由器时 `wpa_supplicant` 报：
  `CTRL-EVENT-ASSOC-REJECT status_code=1`，
  驱动 dmesg 报 `sprdwl_report_connection <SSID> failed status code:1!`；
- 连手机热点时：`ASSOCIATING -> ASSOCIATED` 后 AP 立刻 deauth **reason 13 (INVALID_IE)**，wpa 日志出现
  `Truncated IE in assoc_info - hexdump(len=21): 76 77 78 ...`；
- 设 `disable_vht=1`、`disable_ht40`、`disable_ht`（纯 802.11a）、固定 BSSID、`disable_powersave=1` 全部无效；
- dmesg 固件版本为 `MARLIN3E_TRUNK_W21.10.3~Project Version:uwe5623_marlin3E_ott`（其它 Marlin3E 固件也可能受影响，见下文）；
- 5 GHz 关联成功时 `req_ies` / 抓到的 assoc request 里 VHT Capabilities IE 是 `bf 2c ...` 而不是 `bf 0c ...`。

> 搜索关键词：`CTRL-EVENT-ASSOC-REJECT status_code=1`、`INVALID_IE reason 13`、`Truncated IE in assoc_info`、`VHT Capabilities bf 2c`、`sprdwl_report_connection failed status code:1`、`uwe5622 5G 连不上`、`UWE5621DS 5GHz 无法连接`、`当贝H5 5G WiFi`、`全志H618 Armbian 5G`。

## 验证环境

| 项目 | 值 |
|---|---|
| 设备 | 当贝 H5 / Transpeed 8K618-T（Allwinner H618） |
| 芯片 | UWE5621DS, Marlin3E, chipid `0x56630001`（3 天线） |
| 内核 | Armbian `6.18.68-current-sunxi64`（aarch64） |
| 驱动 | `armbian/uwe5622`（`sprdwl_ng.ko` + `uwe5622_bsp_sdio.ko`），含 regdomain / 连接状态机本地修补 |
| 驱动源码 | `/root/uwe_fix`（`armbian/uwe5622` 基础上编译） |
| 固件 | `/lib/firmware/uwe5622/wcnmodem.bin`，813056 字节，md5 `35f143a6b75e14a8fbc03cbe24669dcc`，`MARLIN3E_TRUNK_W21.10.3~uwe5623_marlin3E_ott~03-16-2021 17:02:08` |
| 校准文件 | `/lib/firmware/wifi_56630001_3ant.ini`（原厂 3ant） |
| wpa_supplicant | 通用 wpa_supplicant（NetworkManager 管理） |

补丁已验证可对 `armbian/uwe5622` `master`（2026-12-10，commit `42f2b31c`）的 `unisocwifi/cfg80211.c` 干净应用：

```bash
git apply --check patches/0001-unisocwifi-send-rsn-ie-only-on-assoc.patch   # 通过
```

## 根因详解

### 1. 失败的关联请求里 VHT IE 长度错误

用手机热点测试时，wpa_supplicant 打出的关联信息（固件回传给驱动的 `req_ies`，138 字节）：

```text
[SSID IE 已省略] 01 08 ... 2d 1a 6f 01 13 ff ... 7f 09 ... 60 00
bf 2c 31 31 90 03 fe ff 00 00 fe ff 00 00
30 14 01 00 00 0f ac 04 01 00 00 0f ac 04 01 00 00 0f ac 02 00 00
3b 15 80 51 52 53 54 73 74 75 76 77 78 79 7a 7b 7c 7d 7e 7f 80 81 82
dd 06 40 45 da 01 02 00
...
Truncated IE in assoc_info - hexdump(len=21): 76 77 78 79 7a 7b 7c 7d 7e 7f 80 81 82 dd 06 40 45 da 01 02 00
```

- VHT Capabilities IE：EID `bf`，长度字节 `2c`（44）。正确的 VHT Cap IE 载荷只有 12 字节（长度应为 `0c`）。
- 这 44 字节把后面 22 字节的 RSN IE 和 23 字节 Operating Classes IE 的前 10 字节一起吞掉，剩下 21 字节被 wpa 当作新 IE 解析，于是报 `Truncated IE in assoc_info`。
- 手机热点先返回 AssocResp（关联看似成功），随后以此为由 deauth，reason 13 `INVALID_IE`；普通路由器直接 `ASSOC-REJECT status_code=1`。

### 2. 畸形 IE 是固件自己拼出来的

驱动源码里 `struct sprdwl_cmd_connect` 不含 assoc IE，也不含 HT/VHT 能力字段；`sprdwl_cfg80211_connect()` 把 wpa 传下来的 `sme->ie` 整包通过 `WIFI_CMD_SET_IE`（`SPRDWL_IE_ASSOC_REQ`）发给 CP：

```c
if (sme->ie_len > 0) {
    wl_ndev_log(L_DBG, ndev, "set assoc req ie, len %zx\n", sme->ie_len);
    ret = sprdwl_set_ie(vif->priv, vif->ctx_id, SPRDWL_IE_ASSOC_REQ,
                        sme->ie, sme->ie_len);
    if (ret)
        goto err;
}
```

把驱动 `debug_level` 调到 4 抓包，主机发给 CP 的 assoc IE 一共 58 字节：

```text
30 14 01 00 00 0f ac 04 01 00 00 0f ac 04 01 00 00 0f ac 02 00 00   (RSN IE, 22B)
7f 0b 00 00 0a 02 01 40 40 00 00 01 20                              (Extended Capabilities, 13B)
3b 15 80 51 52 53 54 73 74 75 76 77 78 79 7a 7b 7c 7d 7e 7f 80 81 82   (Supported Operating Classes, 23B)
```

**SSID、Supported Rates、HT/VHT Capabilities 等都由固件自己补全**。host 只要把 Extended Capabilities / Operating Classes 这两个额外 IE 一起通过 `SET_IE` 送给固件，固件生成 VHT Cap IE 时长度字段就会错成 `0x2c`；只给 RSN IE 时，固件生成的 VHT IE 恢复为正确的 `bf 0c`（见下）。

这与社区对同款 CP 固件的记录一致：UWE5621DS 的 `SET_IE` 处理有缺陷——扫描时下发完整 probe IE 可能让 CP 崩溃，关联时下发整包 IE 会异常（参考 `qiuTony629/uwe5621ds-rockchip` 的 `UWE5621-WiFi-Fixes`）。

## 修复方法

只改 `unisocwifi/cfg80211.c`（见 [`patches/0001-unisocwifi-send-rsn-ie-only-on-assoc.patch`](patches/0001-unisocwifi-send-rsn-ie-only-on-assoc.patch)）：

1. **`sprdwl_cfg80211_connect()`**：新增 `sprdwl_set_assoc_rsn_ie()`，在 `sme->ie` 中遍历 IE，只提取 `WLAN_EID_RSN`（EID `0x30`），把这一条 RSN IE 通过 `SPRDWL_IE_ASSOC_REQ` 发给固件；不再把整包 IE 发过去。
2. **`sprdwl_cfg80211_scan()`**：跳过 probe request 的 `SET_IE`（只打日志），避免触发 CP 的 SET_IE 问题；普通扫描不受影响。

核心新函数：

```c
/* Full assoc SET_IE can crash CP; WPA2 needs RSN element in assoc req */
static int sprdwl_set_assoc_rsn_ie(struct sprdwl_priv *priv, u8 ctx_id,
                                   const u8 *ie, size_t ie_len)
{
    const u8 *pos = ie, *end = ie + ie_len;
    const u8 *rsn = NULL;
    size_t rsn_len = 0;

    while (pos + 2 <= end) {
        u8 elen = pos[1];

        if (pos + 2 + elen > end)
            break;
        if (pos[0] == WLAN_EID_RSN) {
            rsn = pos;
            rsn_len = 2 + elen;
            break;
        }
        pos += 2 + elen;
    }
    if (!rsn_len)
        return 0;

    return sprdwl_set_ie(priv, ctx_id, SPRDWL_IE_ASSOC_REQ, rsn, rsn_len);
}
```

### 构建与安装

在 uwe5622 驱动源码树根目录（如 `/root/uwe_fix`）：

```bash
# 1) 打补丁
git apply patches/0001-unisocwifi-send-rsn-ie-only-on-assoc.patch
# 或：patch -p1 < patches/0001-unisocwifi-send-rsn-ie-only-on-assoc.patch

# 2) 编译（Armbian 全志 H618 示例；按你的内核版本/配置调整）
make -C /lib/modules/$(uname -r)/build M=$PWD \
  CONFIG_AW_WIFI_DEVICE_UWE5622=y CONFIG_WLAN_UWE5622=m CONFIG_TTY_OVERY_SDIO=m

# 3) 若用较旧 GCC 编译 6.18 内核：必须剥掉 ftrace patchable 段，
#    否则模块加载可能挂死（__patchable_function_entries 对齐问题）
objcopy --remove-section __patchable_function_entries \
        --remove-section .rela__patchable_function_entries \
        unisocwifi/sprdwl_ng.ko unisocwifi/sprdwl_ng.ko.fixed

# 4) 备份原模块、安装新模块、更新 depends、整机重启
cp -a /lib/modules/$(uname -r)/kernel/drivers/net/wireless/uwe5622/unisocwifi/sprdwl_ng.ko \
      /root/sprdwl_ng.ko.orig
cp unisocwifi/sprdwl_ng.ko.fixed \
   /lib/modules/$(uname -r)/kernel/drivers/net/wireless/uwe5622/unisocwifi/sprdwl_ng.ko
depmod -a
reboot
```

> **千万不要热重载 uwe5622 模块**（`rmmod`/`modprobe` 或对 WiFi 的 mmc 控制器 unbind/bind）。全志平台上运行中重载会留下残余 sdiohal 状态，再次加载直接失败甚至卡死（本次排查中踩过一次，只能断电重启）。**一律替换 `.ko` 后整机重启。**

可选（降低延迟，与关联修复无关）：

```bash
echo 'options sprdwl_ng disable_powersave=1' > /etc/modprobe.d/uwe5622-disable-powersave.conf
```

### 验证

修复后连接 5 GHz AP：

```text
unisoc_wifi unisoc_wifi wlan0: set assoc req RSN ie only, len 3a
nl80211: Associated with <AP>
req_ies - hexdump(len=116): [SSID IE 已省略] 01 08 ... 2d 1a ... 7f 09 ... 60 00
  bf 0c b1 31 90 03 fa ff 00 00 fa ff 00 00        <- VHT Cap IE，长度 0x0c 正确
  30 14 01 00 00 0f ac 04 01 00 00 0f ac 04 01 00 00 0f ac 02 00 00   <- RSN IE
  dd 06 40 45 da 01 02 00                          <- WMM
wlan0: freq=5785 MHz
wlan0: State: ASSOCIATING -> ASSOCIATED
wlan0: State: ASSOCIATED -> 4WAY_HANDSHAKE
```

实测结果（当贝 H5，5G AP ch157 / 5785 MHz）：

- `wpa_state=COMPLETED`，约 8 秒完成 WPA2 四次握手；
- 链路 **780.0 MBit/s，VHT-MCS 9，80 MHz，VHT-NSS 2**，信号约 -30 dBm；
- ping 网关 5–10 ms，外网 9–17 ms，20 次 0 丢包；
- 经 5 GHz 拉取 4K HLS 分片速率 30–33 Mbps（当时尚未做 SDIO 调优，见下）；
- 写入模块并 **整机重启后自动连回 5 GHz**（持久化验证通过）。

### 回滚

```bash
cp /root/sprdwl_ng.ko.orig \
   /lib/modules/$(uname -r)/kernel/drivers/net/wireless/uwe5622/unisocwifi/sprdwl_ng.ko
depmod -a
reboot
# 或先在 NetworkManager 禁用 5G 配置（autoconnect no）、启用 2.4G 配置，再排查
```

## 完整排查过程与时间线（2026-12-20，GMT+8）

设备背景：当贝 H5 刷 Armbian 6.18.68（H618，自定义启动路径 `/boot/618/` 使用 6.18 内核 + 自编译 DTB）；2.4 GHz 可用，5 GHz 从 12-19 起一直“能扫描、连不上”。驱动源码 `/root/uwe_fix` 此前已合入 regdomain（从 cfg80211 取监管域）和若干连接状态机加固。

| 时间 | 实验 | 做法 | 结果 / 结论 |
|---|---|---|---|
| 12-19 晚 ~ 12-20 白天 | 基础排除 | 确认 5G 扫描正常（同 AP 2.4G 可用、5G 多个信道可见、信号良好） | 排除射频/天线/扫描问题；问题只在 5G STA 关联/认证路径 |
| 12-20 晚上（实验 1–4） | wpa 参数排查 | `disable_vht=1`、`disable_ht40`、`disable_ht`（退化为纯 802.11a）、固定 BSSID、`disable_powersave=1`、查看 `iw set txpower` | 全部失败；纯 802.11a 也连不上，说明不只是 VHT 被 AP 拒绝；`iw set txpower` 不支持 |
| 12-20 晚（实验 2） | 2 天线 ini | 临时用 `wifi_56630001_2ant.ini`（备份原 3ant）并重载驱动 | 重载后固件 `WIFI_CMD_SYNC_VERSION timeout`，驱动加载失败断网；重启恢复并还原 3ant ini。**教训：不能热重载** |
| 12-20 晚（实验 5 前后） | regdomain 补丁 | 源码打 `0001-unisocwifi-regdomain-from-cfg80211.patch` 重编入模块 | 已是现用模块的一部分，对关联失败无影响 |
| 12-20 约 22:03（实验 6） | 手机热点实验 | 用 Android 手机开 5 GHz 热点抓 wpa 日志 | 关联阶段到达 `ASSOCIATED` 后立刻被 AP deauth **reason 13 INVALID_IE**；wpa 报 `Truncated IE in assoc_info`，`req_ies` 中 VHT IE 为 `bf 2c 31 31 90 03 fe ff 00 00 fe ff 00 00`；`resp_ies` 中 AP 的 VHT IE 正常为 `bf 0c` → **首次锁定畸形 VHT IE** |
| 12-20 约 22:16（实验 7） | debug_level=4 驱动抓包 | 抓 host → CP 的 `WIFI_CMD_SET_IE` / `WIFI_CMD_CONNECT` | wpa 传下的 assoc IE 仅 58B（RSN 22 + ExtCap 13 + OpClass 23），**不含 SSID/Rates/HT/VHT**；固件 CONNECT 命令返回 OK，6 秒后事件 `WIFI_EVENT_CONNECT ... status=1` → 畸形 IE 由固件自己构造 |
| 12-20 22:18–22:35 | 固件版本排查 | 比对盒内 `wcnmodem.bin`（813056B，`MARLIN3E_TRUNK_W21.10.3`）、`wcnmodem-38222.bin`（内含 `3EAB` = `MARLIN3E_20A_W21.03.3`）、armbian/firmware 新版（947120B，`MARLIN3_19B_W21.05.3`）、原厂 Android 镜像内固件 | 原厂镜像里就是 813056B 同款；尝试把 3EAB 子镜像切片替换后**整机重启**：固件能启动但 2.4G 连上即断，不兼容 → 开机守护自动回滚原固件 |
| 12-20 22:35–22:45 | 找到修复思路 | 检索同款 UWE5621DS（RK3576）社区仓库 `qiuTony629/uwe5621ds-rockchip` 的 `UWE5621-WiFi-Fixes` | 该文档记录此 CP 固件 **SET_IE 处理有 bug**：扫描 probe 全量 IE 会崩 CP，关联整包 IE 会异常，只发 RSN IE 正常（WPA2 需要 RSN 元素） |
| 12-20 22:45–22:48 | 打补丁重编 | 改 `cfg80211.c`（只发 RSN IE + 跳过 probe SET_IE），重新编译；用 `objcopy` 去掉 `__patchable_function_entries` 段；备份原模块，整机重启 | 新模块 md5 `4ec019c03f70d161b3186f0404c2a041`（15935416 B，58 段）；开机正常、2.4G/5G 自动回连成功 |
| 12-20 约 22:49（实验 8） | 验证 5G 关联 | 临时切到 5G AP ch157 测试 | **关联成功**：`wpa_state=COMPLETED`，8 秒完成四次握手；`req_ies` 中 VHT IE 恢复 `bf 0c`；780 Mbps VHT80 2x2；ping 0 丢包 |
| 12-20 22:50–22:53 | 持久化 | `disable_powersave=1` 写入 `/etc/modprobe.d/`；NetworkManager 5G 配置设 autoconnect、优先级 10（2.4G 保留优先级 0 作回落）；整机重启验证 | 重启自动连回 5 GHz；4K 频道 HLS 分片拉取 30–33 Mbps；**5 GHz 修复完成** |
| 12-20 23:00–23:05 | 发现仍未完全流畅 | 分析 4K 直播链路（`rtp://239.3.1.112:3002` 组播 → 盒子 ffmpeg `-c copy` 转 2 秒 HLS 分片，约 9 MB/片 ≈ 36 Mbps；PotPlayer 显示 35029 kbps HEVC 4K50） | 5G 修复后仍偶发缓冲；测得盒子 WiFi `RX≈40 Mbps`（组播进）+ `TX≈31 Mbps`（HLS 出），并发额外 TCP 下载约 19.6 Mbps；同时 `/sys/kernel/debug/mmc*` 显示 **SDIO 仅 25 MHz / 4-bit = 100 Mbps 原始带宽**，实际有效吞吐 ~90 Mbps，已基本打满 → 剩余瓶颈是 SDIO 总线，不是外网/空口（PHY 780 Mbps） |
| 12-20 23:06–23:11 | SDIO 50 MHz 尝试 | 修改 DTB `mmc@4021000` 的 `max-frequency` 25MHz→50MHz（第一次改到未使用的 `/boot/dtb/allwinner/...`，发现启动实际走 `/boot/618/dtb.dtb`，已还原并改对）；预置开机守护（90 秒内 wlan0 未获取 IP 则自动还原 DTB 并重启） | 50 MHz 下 SDIO 枚举后首次数据读失败：`sunxi-mmc 4021000.mmc: data error, sending stop command`；`sdiohal err:dt readl fail ret:-110, system_addr=0x4082c208` → WiFi 未起来；守护自动还原原 DTB 并重启，盒子回到 25 MHz 5G 正常在线 |

额外发现（未修复，供后来者参考）：

1. **ffmpeg RTP 启动丢包**：`/proc/net/snmp` 中 `Udp RcvbufErrors=3826`，与 `/run/rtp2hls/1052.log` 的 `RTP: missed 3826 packets`、`Packet corrupt` 完全对应。原因是默认 UDP 接收缓冲 `net.core.rmem_default=212992` 对 36 Mbps 突发太小，ffmpeg 写 9 MB 分片时 socket 缓冲溢出；可通过调大 `rmem_default`/`rmem_max` 并给 ffmpeg 加 `-buffer_size`、`-max_delay` 优化启动瞬间的画质。
2. **剩余带宽瓶颈**：25 MHz SDIO 是硬上限（理论 100 Mbps）；50 MHz 信号质量不过关。若要让 36 Mbps 4K HDR 组播转发完全稳定，可考虑：USB 有线网卡（RTL8152/8153）/ USB WiFi 网卡绕开板载 SDIO；或确认路由器侧支持 IPTV 组播转单播（udpxy/igmpproxy）以减轻无线组播开销；或降低转发的码率/改用 1080p 源。

## 失败/无效的尝试汇总（避免后来者重复踩坑）

| 尝试 | 结果 | 原因 |
|---|---|---|
| `disable_vht=1` / `disable_ht40` / `disable_ht`（纯 802.11a） | 仍失败 | 不是协商能力问题；固件仍会生成畸形 assoc IE |
| 固定 BSSID 连接 | 仍失败 | 与扫描/漫游无关 |
| 关闭省电（`disable_powersave=1`） | 只改善 ping 延迟，无法关联 | 省电不影响 assoc IE 构造 |
| 2ant 校准 ini（`wifi_56630001_2ant.ini`） | 驱动加载失败（SYNC_VERSION timeout） | 该机是 3ant 产线校准；且不能热重载模块 |
| 换旧固件 `MARLIN3E_20A_W21.03.3`（从 `wcnmodem-38222.bin` 切 3EAB） | 2.4G 连上即断 | 与现驱动/校准不兼容；不要盲目替换固件 |
| 修改 wiphy VHT 能力 / 让 host 发 VHT IE | 未采用 | 由 `SET_IE` 整包触发，正确做法是只发 RSN IE |
| 提高 SDIO 时钟到 50 MHz（DTB `max-frequency`） | SDIO 数据读失败，开机守护自动还原 | 板级/控制器在 50 MHz 下信号不过关；可再试 40 MHz 或换总线 |
| 运行中 `rmmod/modprobe` 热重载驱动或 mmc unbind/bind | 盒子挂死，只能断电 | 全志 AW 平台 remove 路径不完整，会残留 sdiohal 状态；必须重启 |

## 讨论与引用

- 修复思路来源：`qiuTony629/uwe5621ds-rockchip` → `docs/UWE5621-WiFi-Fixes`（同款 UWE5621DS，RK3576）：明确指出 CP 固件 `SET_IE` 问题；
- 驱动源码：`armbian/uwe5622`（`unisocwifi/cfg80211.c`, `cmdevt.c`）；
- 同 chipid（`0x56630001`）参考：`blissfulgit/amlogic-s905l2-uwe5621`（S905L2，UWE5621DS 的 Armbian 适配；其 firmware README 提醒 `wifi_56630001_3ant.ini` 为逐机校准）；
- 相关 issue：`orangepi-xunlong/linux-orangepi#98`（UWE5622 驱动/固件问题讨论）。

### 搜索关键词 / Keywords

当贝H5 5G连不上 · 当贝H5 5GHz WiFi · 全志H618 5G WiFi 无法连接 · H618 Armbian 5G · Transpeed 8K618-T WiFi · UWE5621DS 5GHz · UWE5622 5G 连不上 · uwe5622 5GHz assoc reject · sprdwl_ng 5G · sprdwl_report_connection failed status code 1 · CTRL-EVENT-ASSOC-REJECT status_code=1 · INVALID_IE reason 13 · Truncated IE in assoc_info · VHT Capabilities IE bf 2c · WIFI_CMD_SET_IE · SPRDWL_IE_ASSOC_REQ · Marlin3E firmware bug · UNISOC UWE5621DS Linux 5G fix · UWE5621DS 5GHz driver patch · Armbian H618 WiFi fix · Orange Pi Zero 3 UWE5622 5G · uwe5622 5ghz fix · unisoc uwe5622 linux 5ghz association

## License

Patch is **GPL-2.0** (derived from the Linux kernel / `armbian/uwe5622` driver). Documentation is CC BY 4.0 unless noted.

---

# English Summary

## Symptom

On **UNISOC UWE5621DS / UWE5622 (Marlin3E, chipid `0x56630001`)** with the `sprdwl_ng` driver (Allwinner H618 TV box running Armbian `6.18.68-current-sunxi64`, firmware `MARLIN3E_TRUNK_W21.10.3`):

- 2.4 GHz works; **5 GHz scanning works** but every 5 GHz STA association fails.
- Router: `CTRL-EVENT-ASSOC-REJECT status_code=1`, driver logs `sprdwl_report_connection ... failed status code:1!`.
- Phone hotspot: association briefly reaches `ASSOCIATED`, then the AP deauths with **reason 13 (`INVALID_IE`)**; wpa_supplicant logs `Truncated IE in assoc_info - hexdump(len=21): 76 77 78 ...`.
- `disable_vht`, `disable_ht40`, `disable_ht`, fixed BSSID, disabling powersave do not help.

## Root cause

wpa_supplicant passes the full assoc IE blob (RSN 22 B + Extended Capabilities 13 B + Supported Operating Classes 23 B = 58 B) to `sprdwl_cfg80211_connect()`, which forwards it verbatim to the CP with `WIFI_CMD_SET_IE` (`SPRDWL_IE_ASSOC_REQ`). With those extra IEs present, the **firmware** builds the association request with a malformed **VHT Capabilities IE**: EID `bf`, length `0x2c` (44) instead of `0x0c` (12). In the captured `req_ies` (138 B) the 44-byte VHT payload (`31 31 90 03 ...`) swallows the 22-byte RSN IE and the first 10 bytes of the Operating Classes IE; the remaining 21 bytes (`76 77 ...`) make wpa_supplicant report `Truncated IE in assoc_info`. The AP rejects the association (`status_code=1`) or deauths with `INVALID_IE`. SSID, Supported Rates, HT/VHT IEs are added by the firmware itself — the host only sends the 58-byte blob.

## Fix

In `unisocwifi/cfg80211.c`:

1. `sprdwl_cfg80211_connect()`: new `sprdwl_set_assoc_rsn_ie()` scans `sme->ie` and sends **only the RSN IE** via `SPRDWL_IE_ASSOC_REQ`.
2. `sprdwl_cfg80211_scan()`: skip `SET_IE` for probe requests (avoids the CP SET_IE bug; scans still work).

Build and install: see commands above; **strip `__patchable_function_entries` / `.rela__patchable_function_entries` with `objcopy` when building with an older GCC for 6.18**, then replace `sprdwl_ng.ko`, `depmod -a`, and **reboot**. Never hot-reload the uwe5622 modules on Allwinner (it wedges the SDIO state and can hang the box).

## Result

- `wpa_state=COMPLETED` in ~8 s, AP on ch157/5785 MHz; `req_ies` (116 B) now contains a **valid `bf 0c` VHT Cap IE** followed by RSN and WMM IEs.
- Link: **780 Mbps** (VHT-MCS9, 80 MHz, 2x2), RSSI ~ -30 dBm; gateway ping 5–10 ms, 0% loss.
- Survives reboot with auto-connect (NetworkManager profile autoconnect, `disable_powersave=1` in `/etc/modprobe.d/`).
- Tested against `armbian/uwe5622` `master` (`42f2b31c`, 2026-12-10); patch applies cleanly.

## Detailed diagnostics (condensed)

| Time (GMT+8) | Test | Outcome |
|---|---|---|
| Dec 20, ~22:03 | Phone 5 GHz hotspot | Reached `ASSOCIATED`, deauth reason 13 `INVALID_IE`; `req_ies` showed `bf 2c 31 31 90 03 fe ff 00 00 fe ff 00 00`; wpa `Truncated IE in assoc_info` |
| ~22:16 | Driver `debug_level=4` capture | Host sends only 58 B (RSN+ExtCap+OpClass) via `SET_IE`; firmware builds HT/VHT itself; CONNECT rsp OK, 6 s later event status=1 |
| 22:18–22:35 | Firmware versions | Box firmware 813056 B `MARLIN3E_TRUNK_W21.10.3` (same as stock Android); `3EAB` (`MARLIN3E_20A_W21.03.3`) tested — 2.4 GHz connects then drops (incompatible, auto-rolled back) |
| 22:45–22:48 | RSN-only + skip probe SET_IE patch, rebuild, reboot | Boot OK, module md5 `4ec019c0...` |
| ~22:49 | 5 GHz association | **Success**, `wpa_state=COMPLETED`, `bf 0c`, 780 Mbps VHT80 2x2 |
| 22:50–22:53 | Persistence | `disable_powersave=1` in `/etc/modprobe.d/`, NM 5G profile autoconnect priority 10; reboot auto-connects on 5 GHz |
| 23:00–23:05 | Remaining buffering investigation | 4K HDR relay is ~35 Mbps (`rtp://...` multicast in, HLS out); box `RX≈40 Mbps`, `TX≈31 Mbps`; `/sys/kernel/debug/mmc*` shows **SDIO 25 MHz / 4-bit = 100 Mbps raw**, ~90 Mbps payload saturates it. UDP `RcvbufErrors=3826` at ffmpeg start due to `rmem_default=212992` |
| 23:06–23:11 | SDIO 50 MHz attempt | Patch active DTB (`/boot/618/dtb.dtb`) `max-frequency` 25→50 MHz with boot rollback guard: SDIO enumerated but first data read failed (`sunxi-mmc 4021000.mmc: data error, sending stop command`, `sdiohal err:dt readl fail ret:-110`); guard restored original DTB and rebooted; box back on 5 GHz at 25 MHz |

Failed/ineffective attempts: `disable_vht`/`disable_ht40`/`disable_ht`, fixed BSSID, disable powersave, 2-antenna calibration ini (caused `SYNC_VERSION` timeout; must not hot-reload), old `3EAB` firmware (2.4 GHz drop), SDIO 50 MHz DTB (SDIO data errors), hot module reload (hangs Allwinner boxes). See [`docs/evidence.md`](docs/evidence.md) for raw log excerpts.
