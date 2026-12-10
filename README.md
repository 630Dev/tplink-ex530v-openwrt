**English** · [Türkçe](README.tr.md)

# OpenWrt for TP-Link EX530v — extended fork

A fork of [laserbirdx/tplink-ex530v-openwrt](https://github.com/laserbirdx/tplink-ex530v-openwrt).
It keeps the upstream port intact and adds a few things on top: an up-to-date
`bridger` pin, an mDNS reflector across subnets, diagnostic tooling, USB
tethering, working HTTPS and Terminal, carrier IPTV, and a rewritten build guide
covering the traps that cost real time.

No upstream file has been reinterpreted; no upstream behaviour has been changed.

> **Unofficial.** This board is not in upstream OpenWrt. First installation needs
> a serial console. Take a full flash backup first. You do this at your own risk.

---

## Hardware

Taken from the upstream port's documentation
([laserbirdx/tplink-ex530v-openwrt](https://github.com/laserbirdx/tplink-ex530v-openwrt)).

| Component | Details |
|---|---|
| SoC | Airoha / EcoNet EN7523 (EN7562CT), dual-core ARM, 32-bit ARMv7 mode |
| RAM | 512 MiB (496 MiB usable) |
| Flash | 512 MiB SPI-NAND, Micron MT29F4G01ABAFD (256 KiB eraseblock, 4 KiB page) |
| Wi-Fi | MediaTek MT7916 on PCIe, 2.4 GHz + 5 GHz 802.11ax (`mt7915e`), up to 160 MHz |
| Ethernet | 4× GbE: `lan1`, `lan2`, `lan3`, `wan` |
| USB | 1× USB port |
| Serial | `ttyS0`, 115200 8N1, 3.3 V |
| Bootloader | vendor EcoNet U-Boot 2014 (`ECNT>` prompt), dual-image (A/B) |
| Stock firmware | Linux 4.4.115, slot A only (slot B empty from the factory) |

The MAC address is read from the `misc` partition (`0x8f100`) and the MT7916
calibration data from `misc` + `0x100000` (4 KiB), so nothing unit-specific has
to be copied by hand.

---

## What this fork does

| # | Change | Why |
|---|--------|-----|
| 1 | `bridger` pinned to `2026.09.18~2a2d1261` | Upstream ships `2026-03-23`. That version cannot read tc hardware counters on kernel 6.18 — by-handle `GETTFILTER` returns `ENOENT`. Flows were deleted and re-created every second. |
| 2 | mDNS reflector (`avahi`, `umdns`) baked in, preconfigured | Router mode puts clients on a second subnet, which breaks AirPrint, AirPlay, Chromecast and HomeKit discovery. The reflector restores it. |
| 3 | Diagnostics and tooling added to the image | `tc`, `tcpdump`, `ethtool`, `mtr`, `htop`, `nano`, `screen`, `tmux`, `dig`, `arp-scan`, `bridge` and storage tools, so a router-mode device can be debugged without a package feed. |
| 4 | USB tethering | An Android (RNDIS/NCM) or iPhone (ipheth) plugged into USB becomes the WAN automatically via `usb0`. Preferred over the wired WAN, falls back when unplugged. |
| 5 | HTTPS works out of the box | `px5g-mbedtls` generates the uhttpd certificate on first boot. The stock image listened on 443 but never created a certificate, so the port refused every connection. Certificates carry a matching `subjectAltName`, because browsers ignore `CN` and Chromium will not let you through an iframe without it. |
| 6 | LuCI Terminal works | `ttyd` exited immediately with libwebsockets 5.1 (single-line upstream bug), and its iframe was `http://` on an `https://` page, so browsers blocked it as mixed content. Both fixed. |
| 7 | Local `.apk` upload works | LuCI's "Upload Package" rejected locally built packages with `UNTRUSTED signature`. |
| 8 | Carrier IPTV, one command | `iptv-apply tivibu` / `tvplus` sets up Tivibu (VLAN 55) or Superonline TV+ (VLAN 103) as a switch-level VLAN bridge, with no kernel patch. `docs/IPTV.md`. |
| 9 | Zapret DPI bypass / censorship bypass prerequisites | Kernel modules (`kmod-nft-queue`, `kmod-nfnetlink-queue`) and userspace libs (`libnetfilter-queue1`, `coreutils`), so the prebuilt `zapret` and `luci-app-zapret` packages install at runtime. Plus a flowtable gate that keeps hardware offload usable: without it, offloaded flows skip netfilter and the bypass silently fails for LAN clients. See `docs/ZAPRET.md`. |
| 10 | Build documentation rewritten | `docs/BUILD.md`. Covers three environment problems that each point somewhere other than the cause. |

Full reasoning: [`docs/OUR-CHANGES.md`](docs/OUR-CHANGES.md).

---

## Quick start

```sh
# LuCI over HTTPS (accept the self-signed certificate once)
https://192.168.1.1

# Terminal tab needs its own certificate accepted once, directly:
https://192.168.1.1:7681

# phone as WAN: just plug it in and turn tethering on
# carrier IPTV (Tivibu / Superonline TV+):
iptv-apply tivibu lan3
iptv-apply tvplus lan3
iptv-apply status
iptv-apply off
```

---

## Repository layout

```
README.md                      this file
CHANGELOG.md                   chronological change log
openwrt/
  airoha-ex530v.diff           upstream port patch — UNCHANGED, applied verbatim
  our-additions.diff           this fork's only tracked source change (bridger pin)
  diffconfig                   full .config used to build the release images
files/                         first-boot defaults, copied to the tree root
  etc/avahi/avahi-daemon.conf  mDNS reflector config (this fork)
  etc/uci-defaults/94-zapret-flowgate  enable the zapret flowtable gate (this fork)
  etc/uci-defaults/95-enable-avahi   enables avahi on first boot (this fork)
  etc/uci-defaults/96-usb-tethering  USB tethering WAN (this fork)
  etc/uci-defaults/97-ttyd-ssl       ttyd certificate + ssl=1 (this fork)
  etc/uci-defaults/98-iptv-reapply   restore IPTV profile after reset (this fork)
  etc/init.d/zapret-flowgate   gate flow offload at N packets (this fork)
  etc/hotplug.d/net/40-usb-tethering ifup when the phone appears (this fork)
  etc/config/iptv              IPTV profile store, default 'none' (this fork)
  usr/sbin/iptv-apply          tivibu / tvplus / off / status (this fork)
  usr/libexec/package-manager-call   allow untrusted .apk upload (this fork)
  etc/modules.conf             options mt7915e wed_enable=1 (upstream)
  etc/rc.local                 upstream first-boot defaults
  etc/board.d/02_network       upstream
  etc/hotplug.d/net/30-ex530v-flowtable   upstream
  etc/uci-defaults/90-ex530v-wed          upstream
  www/luci-static/.../25_storage.js       upstream
target/linux/airoha/dts/
  en7523-tplink_ex530v_v1.dts  upstream DTS — UNCHANGED
docs/
  OUR-CHANGES.md               what changed, and why
  BUILD.md                     build guide + the traps
  TESTING.md                   measured on real hardware
  ROUTER-MODE.md               dumb AP vs router mode, with configs
  USB-TETHERING.md             share a phone's internet over USB
  IPTV.md                      carrier IPTV (Tivibu / TV+) switch-level bridge
  ZAPRET.md                    DPI / censorship bypass (zapret) prerequisites and install
  u-boot.md                    vendor U-Boot: slots, image header, boot flags
  wifi-offload.md              Wi-Fi datapath (PPE/WDMA/WED) and NPU bring-up
assets/
  uart.jpg                     where the UART pads are on the board
```

Every document has a Turkish twin with the same name plus `.tr.md`, and a
language switcher at the top.

The base tree is **not** in this repo. This is an overlay repo, the same shape as
upstream: you clone the sirherobrine23 fork at a pinned commit and apply this on
top.

---

## Serial console (UART)

<p align="center"><img src="assets/uart.jpg" alt="UART pads" width="420" /></p>

**The stock board has no UART header.** What you get is four through-holes
(through-hole pads) on the board edge, next to `C216` (the `BOT` side). You have
to either:

- **solder a 4-pin header** into the holes, or
- **hold pogo pins** against the pads — no soldering, but you need a third hand
  (or a clamp) because a pin that slips mid-flash is a bad time.

From left to right as in the photo:

| Pin | Signal | Wire in the photo |
|---|---|---|
| 1 | 3.3 V | not connected |
| 2 | GND | yellow |
| 3 | RX | red |
| 4 | TX | orange |

115200 8N1, 3.3 V. Do not connect the 3.3 V pin. If you see no output, swap
RX and TX.

This is required for the first installation: the stock U-Boot only accepts
`tftpboot` / `bootm` over the serial console, so you need a USB-TTL adapter
(3.3 V) to reach the `ECNT>` prompt.

---

## First boot


| | Value |
|---|---|
| **LAN** | **`192.168.1.1`**, DHCP server |
| **Login** | `root`, no password |
| **Wi-Fi** | enabled and open, `EX530v-OpenWrt-2G` / `EX530v-OpenWrt-5G` |
| **firewall** | flow offloading (software + hardware) enabled |

The device comes up on that address with nothing connected; you set up WAN,
Wi-Fi and everything else yourself.

---

## Build in four steps

```bash
git clone --branch airoha https://sirherobrine23.com.br/airoha/openwrt
cd openwrt
git checkout eca3d0b3356211ef708a750c8514352d37424340   # kernel 6.18.55

cp -a /path/to/this-fork/target/linux/airoha/dts/en7523-tplink_ex530v_v1.dts \
      target/linux/airoha/dts/
git apply /path/to/this-fork/openwrt/airoha-ex530v.diff
git apply /path/to/this-fork/openwrt/our-additions.diff
cp -a /path/to/this-fork/files .
cp /path/to/this-fork/openwrt/diffconfig .config

./scripts/feeds update -a && ./scripts/feeds install -a
make defconfig
make -j$(nproc) FAKEROOT=/usr/bin/fakeroot-sysv
```

On Ubuntu 24.04, `FAKEROOT=/usr/bin/fakeroot-sysv` is **not optional**. Without
it the build dies at packaging with `libfakeroot: connect: Connection refused`.
The reason, and the other two traps, are in `docs/BUILD.md`.

Output:

```
bin/targets/airoha/en7523/
  …-initramfs-kernel.bin        RAM boot (TFTP), writes nothing to flash
  …-squashfs-sysupgrade.bin     install / upgrade
  …-squashfs-slotb-kernel.bin   slot B kernel, part 1 of the sysupgrade image
  …-squashfs-rootfs.squashfs    rootfs, part 2 of the sysupgrade image
```

---

## Publishing as your own fork

This directory is already a git repository with one commit. To publish it:

```bash
# 1. create an empty repo on GitHub, e.g. <you>/tplink-ex530v-openwrt
# 2. from this directory:
git remote add mine git@github.com:<you>/tplink-ex530v-openwrt.git
git push -u mine main
```

If you want GitHub to show it as a real *fork* (with the "forked from" banner),
fork via the web UI first, then force-push this history over it:

```bash
git remote add mine git@github.com:<you>/tplink-ex530v-openwrt.git
git push -u --force mine main
```

---

## Status on real hardware

Verified on an EX530v v1 running kernel 6.18.55:

| Feature | Result |
|---|---|
| Boot from flash, UBI rootfs + overlay | working |
| Wired throughput | ~900 Mbps |
| Wi-Fi upload (NPU → PPE) | 519 Mbps, CPU 5–7 % |
| Wi-Fi download, **router mode** (PPE → WDMA → WED) | **~850 Mbps** |
| Wi-Fi download, dumb AP bridge mode | ~500 Mbps |
| NPU firmware | OpenNPU v8.0.0_KITE, 4/4 cores self-test ok |
| mDNS across subnets | avahi reflector, enabled at first boot |

Two things to know before chasing the same numbers:

- **Dumb AP bridge mode does not use the WED hardware path.** bridger attaches a
  software eBPF redirect (`bridger_input`, verified on all six bridge ports) and
  deliberately emits no tc-flower rules for bridged flows — its `flow.c` gates on
  `!dev->br`. Bridge mode is therefore CPU-forwarded software bridging and tops
  out around 500 Mbps on this SoC.
- **`firmware: unavailable` in `/sys/kernel/debug/airoha_npu/status` does not
  mean the NPU failed.** The EN7523 firmware does not implement
  `GET_NPU_VERSION`, so the status file cannot report a version and always prints
  that string. The NPU's own UART output is authoritative: look for
  `NPU Version: OpenNPU v8.0.0_KITE` and four `self-test ok` lines.

Measurements and details: [`docs/TESTING.md`](docs/TESTING.md).

---

## License

GPL-2.0, same as upstream OpenWrt and the Linux kernel. Upstream port copyright
belongs to its author; see `LICENSE` and the upstream repository.
