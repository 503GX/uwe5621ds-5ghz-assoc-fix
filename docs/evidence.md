# Evidence (raw log excerpts)

Collected on a Dangbei H5 / Transpeed 8K618-T (Allwinner H618, UWE5621DS Marlin3E, chipid
`0x56630001`), Armbian `6.18.68-current-sunxi64`, firmware
`MARLIN3E_TRUNK_W21.10.3~uwe5623_marlin3E_ott~03-16-2021 17:02:08`
(`/lib/firmware/uwe5622/wcnmodem.bin`, 813056 B, md5 `35f143a6b75e14a8fbc03cbe24669dcc`).

Personal identifiers (SSID names, BSSIDs, MACs, LAN addresses) are redacted/omitted below.

## 1. Before the fix — phone hotspot, 5 GHz (ch149 / 5745 MHz)

wpa_supplicant receives the association info reported by the firmware after the AP accepts the
association. `req_ies` contains a VHT Capabilities IE (EID `bf`) with length byte `2c` (44)
instead of `0c` (12):

```text
wlan0: Association info event
req_ies - hexdump(len=138): [SSID IE omitted] 01 08 8c 98 b0 12 24 48 60 6c
 2e 01 00 dd 07 00 50 f2 02 00 01 00 2d 1a 6f 01 13 ff 00 00 00 00 00 00 00 00 00 00 00
 00 00 00 00 00 00 00 00 00 00 7f 09 00 00 0a 02 01 40 40 60 00
 bf 2c 31 31 90 03 fe ff 00 00 fe ff 00 00
 30 14 01 00 00 0f ac 04 01 00 00 0f ac 04 01 00 00 0f ac 02 00 00
 3b 15 80 51 52 53 54 73 74 75 76 77 78 79 7a 7b 7c 7d 7e 7f 80 81 82
 dd 06 40 45 da 01 02 00
resp_ies - hexdump(len=132): ... bf 0c b2 79 81 33 fa ff 0c 03 fa ff 0c 23 c0 05 01 9b 00 fa ff ...
wlan0: freq=5745 MHz
Truncated IE in assoc_info - hexdump(len=21): 76 77 78 79 7a 7b 7c 7d 7e 7f 80 81 82 dd 06 40 45 da 01 02 00
```

The 44-byte VHT payload starting at `31 31 90 03 ...` consumes the 22-byte RSN IE and the first
10 bytes of the 23-byte Operating Classes IE (`3b 15 80 51 ... 75`), leaving 21 bytes that
wpa_supplicant tries to parse as a new IE — hence `Truncated IE`. The AP-side response has a
normal `bf 0c` VHT IE. The AP then deauthenticates with reason 13 (`INVALID_IE`).

Against a router (5 GHz, ch157/5785 MHz) the same malformed assoc request is rejected directly:

```text
CTRL-EVENT-ASSOC-REJECT status_code=1
sprdwl_report_connection <AP> failed status code:1!
```

Driver capture (`debug_level=4`) of `WIFI_CMD_SET_IE` showed the host only sends a 58-byte blob
to the firmware:

```text
30 14 01 00 00 0f ac 04 01 00 00 0f ac 04 01 00 00 0f ac 02 00 00   RSN IE (22 B)
7f 0b 00 00 0a 02 01 40 40 00 00 01 20                              Extended Capabilities (13 B)
3b 15 80 51 52 53 54 73 74 75 76 77 78 79 7a 7b 7c 7d 7e 7f 80 81 82   Supported Operating Classes (23 B)
```

SSID, Supported Rates and HT/VHT IEs are added by the firmware itself. CONNECT command returned
OK; ~6 s later `WIFI_EVENT_CONNECT` reported `status=1`.

## 2. After the fix — router, 5 GHz ch157/5785 MHz

Driver log:

```text
unisoc_wifi unisoc_wifi wlan0: set assoc req RSN ie only, len 3a
```

wpa_supplicant now sees a well-formed `req_ies` (116 B) with `bf 0c`:

```text
nl80211: Associated with <AP>
req_ies - hexdump(len=116): [SSID IE omitted] 01 08 8c 98 b0 12 24 48 60 6c 2e 01 00
 dd 07 00 50 f2 02 00 01 00 2d 1a ef 01 13 ff ff 00 00 01 00 00 00 00 00
 00 00 00 00 00 00 00 00 00 00 00 00 7f 09 00 00 00 00 00 00 00 60 00
 bf 0c b1 31 90 03 fa ff 00 00 fa ff 00 00
 30 14 01 00 00 0f ac 04 01 00 00 0f ac 04 01 00 00 0f ac 02 00 00
 dd 06 40 45 da 01 02 00
resp_ies - hexdump(len=202): ...
wlan0: freq=5785 MHz
wlan0: State: ASSOCIATING -> ASSOCIATED
wlan0: State: ASSOCIATED -> 4WAY_HANDSHAKE
```

Driver log:

```text
unisoc_wifi unisoc_wifi wlan0: sprdwl_report_connection channel num:157
unisoc_wifi unisoc_wifi wlan0: sprdwl_report_connection connect to <AP> (<BSSID>)
```

`iw dev wlan0 link` reported 780.0 MBit/s (VHT-MCS 9, 80 MHz, VHT-NSS 2), signal about -30 dBm.
`wpa_state` became `COMPLETED` after the 4-way handshake; gateway ping 5–10 ms, internet
9–17 ms, 0% loss over 20 pings.

## 3. Remaining throughput observations after the association fix

The box was relaying a 4K HDR IPTV stream: `ffmpeg -c copy` from multicast RTP
(`rtp://239.3.1.112:3002`) to 2-second HLS segments (~9 MB each, ~35–36 Mbps; player showed
HEVC 3840x2160 50fps, ~35029 kbps). While playing:

- `wlan0` counters over 5 s: RX delta 24,779,373 B = **~39.6 Mbps** (multicast in),
  TX delta 19,602,095 B = **~31.4 Mbps** (HLS out). A concurrent 25 MB HTTP download from the
  box measured 19.6 Mbps, i.e. total TX ≈ 50 Mbps while RX ≈ 40 Mbps.
- SDIO host: `/sys/kernel/debug/mmc*/ios` showed `clock: 25000000 Hz`, `bus width: 4 bits`,
  `timing spec: sd high-speed` → 100 Mbps raw, ~90 Mbps measured IP payload → **SDIO bus
  saturation** (PHY link was 780 Mbps VHT80).
- `Udp: RcvbufErrors = 3826` in `/proc/net/snmp`, matching `/run/rtp2hls/1052.log`:
  `RTP: missed 3826 packets`, `Packet corrupt`, `max delay reached`. Cause: default
  `net.core.rmem_default = 212992` too small for 36 Mbps bursts while ffmpeg writes 9 MB segments.
- Attempt to raise SDIO clock to 50 MHz by patching the active DTB
  (`/boot/618/dtb.dtb`, property `/soc/mmc@4021000/max-frequency` 25000000 → 50000000, with a
  boot-time rollback guard) failed:

```text
sdiohal:sdiohal_probe: func->class=0, vendor=0x0000, device=0x0000, func_num=0x0001, clock=50000000
sunxi-mmc 4021000.mmc: data error, sending stop command
sdiohal err:dt readl fail ret:-110, system_addr=0x4082c208
```

  The guard restored the original DTB (md5 `233daa48586748cabc9e29705d8d4009`) and rebooted; the
  box returned on 5 GHz at 25 MHz.

This explains why 5 GHz association is fixed but relaying a ~35 Mbps 4K HDR stream can still
stutter: the 25 MHz SDIO bus is the next bottleneck. See README "额外发现" for options (USB NIC /
USB Wi-Fi, router multicast-to-unicast, lower bitrate).
