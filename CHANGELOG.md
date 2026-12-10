**English** · [Türkçe](CHANGELOG.tr.md)

# Changelog

Newest first. No version numbers — this is an overlay repo applied on top of
`eca3d0b335`.

---

## 2026-12-08

### Added
- **Flowtable gate for zapret** (`files/etc/init.d/zapret-flowgate`,
  `files/etc/uci-defaults/94-zapret-flowgate`). fw4 offloads a flow from its
  first packet and the flowtable hooks `ingress`, so `nfqws` never sees the TLS
  ClientHello and desync does nothing for **forwarded** traffic — while a
  `curl` from the router keeps working and hides it. Disabling offload fixes the
  bypass and drops this board from ~863 to ~229 Mbps. The gate adds
  `ct original packets gt 9` to the offload rule: the first nine packets go
  through netfilter, the rest is offloaded. Measured: ~700 Mbps with the bypass
  working. Replaces the old "just turn hardware offload off" advice.
- **Zapret prerequisites** (`docs/ZAPRET.md`): the image now carries everything
  [remittor/zapret-openwrt](https://github.com/remittor/zapret-openwrt) needs,
  so the prebuilt `arm_cortex-a7` `.apk` can be installed at runtime. Zapret is
  a DPI / censorship bypass tool for getting past ISP-level censorship. It is
  not in the OpenWrt package tree, but its kernel dependency cannot be added
  after the fact, which is why it belongs here: `kmod-nft-queue` and
  `kmod-nfnetlink-queue` (NFQUEUE), `libnetfilter-queue1`, `coreutils` plus
  `coreutils-sleep`/`-sort`, and `gzip`.
- **Carrier IPTV docs** (`docs/IPTV.md`): Tivibu (VLAN 55) and Superonline TV+
  (VLAN 103) arrive tagged on the WAN fibre and must be handed untagged to the
  set-top box on one LAN socket. On the EX530v this is a **switch-level VLAN
  bridge with no kernel patch** — the MT7530 DSA driver already implements
  `vlan_filtering`, so `bridge-vlan` in `/etc/config/network` is enough. The
  EX20v reference port needed a kernel patch plus a debugfs knob because its
  EN7528 has no DSA switch.
- `ip-bridge` package, required for the `bridge` tool used to inspect and set
  VLAN membership.
- **HTTPS on LuCI**: `px5g-mbedtls` is now in the image, so `uhttpd`'s init
  script can generate `/etc/uhttpd.crt` and `/etc/uhttpd.key` on first boot.
  Until now it started without them and port 443 refused connections.
- **ttyd over HTTPS**: `files/etc/uci-defaults/97-ttyd-ssl` creates a PEM pair
  with `px5g`, points ttyd at it and sets `ssl=1`. LuCI's terminal page builds
  its iframe URL from ttyd's `ssl` option, so an `http://` iframe on an
  `https://` page was being blocked as mixed content — that was the blank
  Terminal page.
- The certificates now carry a matching `subjectAltName` for the LAN address.
  `CN` alone is ignored by current browsers, and Chromium inside an iframe has
  no "proceed anyway" button. Duplicate SAN entries are worse than none:
  Firefox answers `MOZILLA_PKIX_ERROR_SELF_SIGNED_CERT`, which cannot be
  overridden at all. One SAN per address, LAN address once, no critical EKU.
  Accept the certificate once on `https://<ip>:7681` and the Terminal tab
  works.
- `openwrt/patches/ttyd-110-run-libuv-loop-directly.patch`: with
  libwebsockets 5.1, ttyd 1.7.7 prints `Listening on port: 7681` and exits 0,
  which LuCI reports as "connection refused". `lws_service()` only runs one
  loop turn on a foreign libuv loop, so run `uv_run()` directly instead.
  Tracked upstream as `openwrt/packages#31418` (PR `#31426`).

### Removed
- `mesh11sd` and `wpad-mesh-mbedtls` are no longer in the config. 802.11s only
  works between two OpenWrt nodes, there is no second node to test with, and
  802.11s cannot interoperate with EasyMesh/Multi-AP (which is what TP-Link
  speaks). `hostapd-mbedtls` is back.

### Changed
- `docs/ZAPRET.md` and its Turkish twin now say plainly what the package is
  for: getting past ISP-level DPI filtering and censorship, not a generic
  "DPI bypass". The package list was corrected against the real v0.3.0
  manifest, the `v0.2.2` claim fixed to `v0.3.0`, and `tpws` marked unusable
  because `kmod-nft-tproxy` is not in the image.
- `docs/OUR-CHANGES.md` / `.tr.md` gained a Zapret section (7) and an IPTV
  section (8), so the reasoning sits next to the other changes. The Turkish page
  also gained the USB tethering section it was missing, and its numbering now
  matches the English one.
- `openwrt/diffconfig` regenerated from the build tree that produced the
  current image, so it now actually contains the USB tethering and ttyd
  packages instead of only the original set.
- Documentation is now English by default. Every document has a Turkish twin
  (`*.tr.md`) and a one-click switcher at the top. That includes
  `docs/u-boot.md` and `docs/wifi-offload.md`.
- The UART section now states that the stock board has **no header**: you either
  solder a 4-pin header into the pads or hold pogo pins against them.

### Fixed
- The release notes and README claimed the image defaults to LAN
  `192.168.2.1`. That was wrong: the image comes up on **`192.168.1.1`**, from
  the standard OpenWrt default generated by `02_network`. `192.168.2.0/24` is
  the subnet you pick when switching to router mode; it is not in the image.
  - `README` and both release notes trimmed to: default address `192.168.1.1`,
    everything else is configured by the user
  - `docs/ROUTER-MODE.md`: one-line note that `192.168.2.0/24` is an example

### Added
- **USB tethering**: share a phone's internet over USB
  - Android: `kmod-usb-net-rndis`, `kmod-usb-net-cdc-ncm`,
    `kmod-usb-net-cdc-ether`
  - iPhone: `kmod-usb-net-ipheth` + `usbmuxd` + `libimobiledevice-utils`
  - `files/etc/uci-defaults/96-usb-tethering`: DHCP client on `usb0`
    (`usbwan`, metric 10), wired `wan` lowered to metric 20, added to the `wan`
    firewall zone
  - `files/etc/hotplug.d/net/40-usb-tethering`: `ifup` when `usb0` appears,
    `ifdown` when it goes away
  - `docs/USB-TETHERING.md`: usage, verification, troubleshooting
- `kmod-usb-acm`, `libimobiledevice`, `libusb-1.0`, `libusbmuxd` dependencies

### Notes
- These modules are tied to the kernel version, so they must be **compiled into
  the image**; `apk add` at runtime cannot work (there is no package feed for
  this target).
- `usbmuxd` starts at boot via `S94usbmuxd`; that is what lets an iPhone trust
  the computer.

### Measurements (this build)
- Wired: ~900 Mbps
- Wi-Fi upload: 519 Mbps, CPU 5–7 % (spec: ~464 Mbps, 6 %)
- Wi-Fi download, router mode: ~850–860 Mbps
- Wi-Fi download, dumb AP: ~500 Mbps
- NPU: OpenNPU v8.0.0_KITE, 4/4 cores self-test ok

---

## 2026-12-06

### Changed
- Sync WiFi/wired speed figures across all docs
- README revised to ~900 Mbps wired / ~850 Mbps router mode

### Added
- mDNS reflector: `avahi-dbus-daemon`, `avahi-utils`,
  `avahi-daemon-service-http`, `avahi-daemon-service-ssh`, `umdns`, `dbus`,
  `libdbus`
- `files/etc/avahi/avahi-daemon.conf` — reflector ready, `allow-interfaces`
  covers both subnets
- `files/etc/uci-defaults/95-enable-avahi` — enables the service on first boot
- Diagnostics: `tcpdump`, `ethtool`, `htop`, `mtr-nojson`, `bind-dig`,
  `arp-scan`, `usbutils`, `pciutils`, `ncdu`
- Shell tooling: `nano`, `screen`, `tmux`, `curl`, `wget-ssl`
- `tc-full`, `ip-full` — so `tc filter show` works without a feed
- Storage: `block-mount`, `e2fsprogs`, `dosfstools`, `f2fs-tools`
- `dnsmasq-full`, `openssh-sftp-server`
- `luci-app-commands`, `luci-app-ttyd`
- `docs/ROUTER-MODE.md` — mode comparison and the switch config

### Changed
- `bridger` pinned to `2026-09-18~2a2d1261` (was `2026-03-23~de7e00a5`). The
  old version could not read hardware flow counters on kernel 6.18; flows were
  deleted and re-created every second. Details: `docs/OUR-CHANGES.md`
- Build documentation rewritten, three environment traps added
- README rewritten

### Notes
- The attempt to embed the NPU firmware into the kernel via
  `CONFIG_EXTRA_FIRMWARE` was dropped. `firmware: unavailable` was a false
  alarm; the NPU firmware boots fine the normal way. See `docs/TESTING.md`.

---

## 2026-12-03

### Added
- `bridger` and `iperf3` added to the image for the first time
- First version of `docs/BUILD.md`

### Notes
- Three build environment problems found and documented: root build, git
  worktree, bundled fakeroot. None of them was a source problem.
- First clean build: `eca3d0b335`, kernel 6.18.55, `rc=0`.

---

## 2026-12-02

### Added
- `bridger` and its dependencies (`kmod-sched-core`, `-act-vlan`, `-bpf`,
  `-flower`, `libbpf`, `libnl-tiny`, `libudebug`)
- `tc-bpf` (verification only, not in the image)

### Notes
- Found the hardware counter bug in the old bridger:
  `Netlink error(-2): Filter with specified priority/protocol not found`,
  followed by `cur_packets=0` and constant flow teardown.
- Confirmed the `bridger_input` BPF program attaches to all six bridge ports
  (`cls_bpf` refcount 7).
- Determined that no tc-flower rule is produced for bridged traffic — the
  `!dev->br` gate in `flow.c`, by design.
