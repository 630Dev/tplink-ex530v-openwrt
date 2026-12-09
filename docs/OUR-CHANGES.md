**English** · [Türkçe](OUR-CHANGES.tr.md)

# What this fork changes, and why

Base: `sirherobrine23.com.br/airoha/openwrt` at `eca3d0b335` (2026-11-19,
kernel 6.18.55).
Port: `laserbirdx/tplink-ex530v-openwrt`, applied verbatim.

Everything below is **additive**. No upstream file content is reinterpreted.

---

## 1. `bridger` version pin

`package/network/services/bridger/Makefile`:

```diff
-PKG_SOURCE_DATE:=2026-03-23
-PKG_SOURCE_VERSION:=de7e00a5a673fdda38d3326b624c45facc6245d2
-PKG_MIRROR_HASH:=480047262ad886699f8abd8b25a8c292b190648d0098d207c2d1e260d0e97ab2
+PKG_SOURCE_DATE:=2026-09-18
+PKG_SOURCE_VERSION:=2a2d1261d12e3054b9e3f9e134f51048bb1ba1ad
+PKG_MIRROR_HASH:=a87c8620ff83d8a1a96b2dba5ef248a3b0ea9c4ea5cac206c05b9c7232c37320
```

This is the only tracked source change in the fork, and the one that matters.

### What was broken

The pinned commit in the base tree is `de7e00a5` (2026-03-23). In `nl.c`,
hardware flow counters were read like this:

```c
msg = bridger_nl_flow_offload_msg(flow, flow->offload_ifindex, RTM_GETTFILTER);
nl_send_auto_complete(cmd_sock, msg);
nl_wait_for_ack(cmd_sock);          /* <- returns ENOENT on 6.18 */
```

A by-handle `GETTFILTER` with no `NLM_F_DUMP` answers `ENOENT` on this kernel.
Consequences, all observed on hardware:

- `cur_packets` stayed `0`
- every flow looked idle and was deleted after 30 update ticks
- flows were re-created on the next packet, forever
- hardware offload entries never survived

Observed log signature (`bridger -d`):

```
bridge_nl_error_cb(916) Netlink error(-2): Filter with specified priority/protocol not found
flow_debug_msg(37) Update flow ... cur_packets=0 avg_packets=0 idle=0
flow_debug_msg(37) Update flow ... cur_packets=0 avg_packets=0 idle=1
```

### The fix

`2a2d1261` replaces the by-handle read with a dump and parses stats properly:

```c
msg = nlmsg_alloc_simple(RTM_GETTFILTER, NLM_F_REQUEST | NLM_F_DUMP);
```

with `TCA_ACT_STATS` / `TCA_STATS_PKT64` parsed in `bridger_nl_cmd_cb()`.

### Why this specific commit

It is the version upstream OpenWrt pins for the same package, so it is known to
build against this package layout, libbpf 1.7 and these `kmod-sched-*`. Newer
commits exist (e.g. adding `mat_status`) but are not needed for bridge
acceleration and would move further from the tested configuration.

### How to confirm the correct binary shipped

Do not trust the manifest alone — check the extracted rootfs:

```sh
strings usr/sbin/bridger | grep -c nl_geterror        # >= 1 on the new build
```

`nl_geterror` exists only in the newer source.

---

## 2. mDNS reflector across subnets

### Why

In **dumb AP** mode clients share the main router's subnet and mDNS just works.

In **router** mode — which is what unlocks the WED hardware path and ~850 Mbps —
the AP puts wireless clients on its own subnet. Multicast does not cross that
boundary, so these stop working from wireless clients:

- AirPrint
- AirPlay / Chromecast
- HomeKit
- `_ipp._tcp`, `_raop._tcp`, `_googlecast._tcp`, `_hap._tcp`, generally

### What was added

`files/etc/avahi/avahi-daemon.conf`:

```ini
[server]
host-name=ex530v-ap
domain-name=local
use-ipv4=yes
use-ipv6=no
enable-dbus=yes
allow-interfaces=br-lan,br-wan,wan,lan1,lan2,lan3

[publish]
publish-addresses=yes
publish-hinfo=no
publish-workstation=no
publish-domain=yes
publish-dns-sd=yes

[reflector]
enable-reflector=yes
reflect-ipv4=yes
reflect-ipv6=no
```

`files/etc/uci-defaults/95-enable-avahi`:

```sh
#!/bin/sh
[ -x /etc/init.d/avahi-daemon ] && /etc/init.d/avahi-daemon enable
exit 0
```

Packages: `avahi-dbus-daemon`, `avahi-utils`, `avahi-daemon-service-http`,
`avahi-daemon-service-ssh`, `umdns`, `dbus`, `libdbus`.

`umdns` is OpenWrt's own lightweight mDNS responder; it is included as a fallback
and for `_ssh._tcp` publishing. `avahi` is the one doing the reflecting.

### Notes

- IPv6 reflection is intentionally off. Enable `use-ipv6=yes` and
  `reflect-ipv6=yes` only after the IPv4 path is confirmed, otherwise failures
  are harder to attribute.
- The reflector needs multicast to reach both sides. If discovery still fails in
  router mode, the usual cause is the **upstream** router filtering multicast on
  the port the AP's WAN is plugged into.

### Verification

```sh
# on the AP
avahi-browse -art | head -40
logread | grep -i avahi
```

Then attempt AirPlay from a wireless device to a wired Apple TV.

---

## 3. Diagnostics and tooling packages

All baked into the image so a router-mode build is debuggable without a working
package feed.

| Group | Packages |
|---|---|
| Network diagnostics | `tcpdump`, `ethtool`, `mtr-nojson`, `bind-dig`, `arp-scan` |
| Process/system | `htop`, `ncdu`, `usbutils`, `pciutils` |
| Shell | `nano`, `screen`, `tmux`, `curl`, `wget-ssl` |
| Traffic control | `tc-full`, `ip-full` |
| Storage | `block-mount`, `e2fsprogs`, `dosfstools`, `f2fs-tools` |
| DNS/DHCP | `dnsmasq-full` |
| SSH | `openssh-sftp-server` |
| LuCI | `luci-app-commands`, `luci-app-ttyd` |
| Deep debug | `bridger`, `iperf3` (+ 4 `kmod-sched-*` from bridger's deps) |

`tc-full` matters specifically: `tc filter show dev X ingress` is how you verify
bridger actually attached its BPF programs and whether flower rules are in
hardware. A build without `tc` makes the bridge path look broken when it is not.

`ip-full` provides the full `ip` with `-s -s` link statistics.

### Cost

Image grows from ~9.6 MB to ~18 MB sysupgrade. Acceptable for a device with
512 MB flash.

---

## 4. USB tethering

A phone plugged into the USB port becomes the WAN.

| Phone | Kernel module |
|---|---|
| Android (RNDIS) | `kmod-usb-net-rndis` |
| Android (NCM) | `kmod-usb-net-cdc-ncm` |
| Android (ECM) | `kmod-usb-net-cdc-ether` |
| iPhone | `kmod-usb-net-ipheth` |

Plus `usbmuxd` and `libimobiledevice-utils` for the iPhone trust handshake.

`files/etc/uci-defaults/96-usb-tethering` creates a DHCP client on `usb0`
(`usbwan`, metric 10), lowers the wired WAN to metric 20 and adds `usbwan` to the
`wan` firewall zone. `files/etc/hotplug.d/net/40-usb-tethering` calls `ifup` when
`usb0` appears and `ifdown` when the cable is pulled.

Details: [`USB-TETHERING.md`](USB-TETHERING.md).

These are kernel modules, so they must be compiled into the image; they cannot be
installed at runtime (the target has no package feed).

---

## 5. Build documentation

See [`BUILD.md`](BUILD.md). Written because three environment problems each
produce errors that point somewhere other than the cause:

1. `make` as root → `tools/tar` fails with `you should not run configure as root`
2. git **worktree** → `apk` rejects `base-files` with `package version is invalid`
3. Ubuntu 24.04 bundled fakeroot → `libfakeroot: connect: Connection refused`
   under any parallelism

Problems 2 and 3 in particular look like source bugs and are not.

---

## 6. LuCI Terminal: ttyd over HTTPS

Two symptoms, both visible on the stock image:

1. LuCI is reachable over HTTP only — `https://192.168.1.1` refuses the
   connection.
2. `Services → Terminal` shows **"connection refused"**.

### The missing certificate

`uhttpd` is configured with `listen_https 0.0.0.0:443` but
`/etc/uhttpd.crt` and `/etc/uhttpd.key` do not exist. `uhttpd`'s init script
only generates them when `/usr/sbin/px5g` (or `/usr/bin/openssl`) is present,
and neither was in the image. So uhttpd quietly started without HTTPS.

Fix: `px5g-mbedtls` is now a package. On first boot the init script generates
`/etc/uhttpd.crt` and `/etc/uhttpd.key` (DER, as uhttpd expects) and uhttpd
starts with `-C`/`-K`.

### Why the Terminal stays blank

LuCI's terminal page embeds ttyd in an iframe and builds the URL as:

```js
src: url || ((ssl === '1' ? 'https' : 'http') + '://'
             + window.location.hostname + ':' + port)
```

With ttyd's `ssl` unset the iframe is `http://…:7681` while LuCI runs on
`https://`, so the browser blocks it as mixed content and the page renders
empty.

Fix: `files/etc/uci-defaults/97-ttyd-ssl` generates a PEM pair with `px5g`
(`-der` omitted, so PEM rather than uhttpd's DER), points ttyd at it and sets
`ssl=1`. LuCI then emits an `https://…:7681` iframe.

### The certificate must have a usable SAN

This is the part that costs an afternoon if you get it wrong. Browsers do not
care about `CN` any more; they only look at `subjectAltName`. And Chromium
inside an **iframe** offers no "proceed anyway" button, so a certificate the
browser dislikes turns the Terminal tab into an error page with no way out.

Three attempts, in order:

| Attempt | Result |
|---|---|
| no SAN at all (px5g without `-addext`) | Chromium refuses; Firefox offers a temporary exception only on top-level navigation |
| SAN, but the LAN IP listed twice | Firefox: `MOZILLA_PKIX_ERROR_SELF_SIGNED_CERT` — this error family has **no** override button |
| one SAN per address, LAN IP once, no EKU | accepted by Edge and Firefox after one click |

`px5g` takes only **one entry per `-addext`** (`give one subjectAltName entry
per -addext`) but repeated flags accumulate, so the clean way is one flag per
address. It also marks `extendedKeyUsage` as `critical`; a plain TLS server
does not need EKU at all, and the critical flag adds a second way to be
rejected.

Both certificates are regenerated when `network.lan.ipaddr` changes (a stamp
file holds the address they were built for), so the SAN keeps matching whatever
address the user browses to.

**One-time step per browser:** open `https://<lan-ip>:7681`, accept the
certificate once. After that the Terminal tab loads silently, because the
iframe is the same origin.

### Why ttyd exited at once (upstream bug)

With `libwebsockets 5.1.0`, ttyd 1.7.7 prints `Listening on port: 7681` and
exits 0 immediately. `src/server.c` calls:

```c
lws_service(context, 0);
```

On a foreign libuv loop lws 5.1 runs a single loop turn there instead of
blocking, so ttyd falls straight through to `lws_context_destroy()`.

Fix: `openwrt/patches/ttyd-110-run-libuv-loop-directly.patch` runs the loop
directly, which is what FreeBSD ports and upstream ttyd do:

```diff
-  lws_service(context, 0);
+  uv_run(server->loop, UV_RUN_DEFAULT);
```

Tracked upstream as `openwrt/packages#31418`; a PR exists (`#31426`).

### Not used: reverse proxy

A reverse proxy under uhttpd would also avoid mixed content, but ttyd's
WebSocket upgrade needs extra proxy configuration. Running ttyd's own TLS is
fewer moving parts.

---

## 7. Zapret prerequisites: NFQUEUE for DPI / censorship bypass

Zapret is a third-party package that gets around ISP-level DPI filtering and
censorship: it rewrites packets so the middlebox cannot match its rules, without
tunnelling anything. Full usage: [`ZAPRET.md`](ZAPRET.md).

This fork does **not** ship Zapret. It ships the part that cannot be installed
later. This target has no package feed, and `nfqws` needs kernel modules, which
are tied to the exact kernel build. Install them at runtime and you get an ABI
mismatch, not a working queue.

| Package | Why it is here |
|---|---|
| `kmod-nft-queue` | the nftables `queue` target — how `nfqws` receives packets |
| `kmod-nfnetlink-queue` | its netlink transport |
| `libnetfilter-queue1` | userspace side of NFQUEUE |
| `coreutils`, `coreutils-sleep`, `coreutils-sort` | zapret's shell scripts call them |
| `gzip`, `curl` | config download and update |

`nftables-json`, `kmod-nft-nat`, `kmod-nft-offload`, `libcap` and `zlib` were
already in the image.

### Install

`remittor/zapret-openwrt` publishes `arm_cortex-a7` builds. Take
`zapret-<ver>-r1.apk` and `luci-app-zapret-<ver>-r1.apk` from the release's
`apk/` directory and:

```sh
apk add --allow-untrusted /tmp/zapret-<ver>-r1.apk
apk add --allow-untrusted /tmp/luci-app-zapret-<ver>-r1.apk
/etc/init.d/rpcd restart
```

`--allow-untrusted` is needed because the package is not signed by a key this
system trusts. `files/usr/libexec/package-manager-call` already passes that flag
for LuCI uploads, so the web "Upload Package" dialog works for them too.

### The strategy is the whole job

`nfqws` is only as good as its argument string. There is no universal value: it
depends on the ISP's DPI. `blockcheck.sh` in `/opt/zapret` tests a matrix of
strategies and prints the ones that pass:

```sh
cd /opt/zapret && ./blockcheck.sh
```

Paste the winner into LuCI → Services → Zapret and press Restart. Settings are
not applied until you do.

### Not included, on purpose

- **`kmod-nft-tproxy`** — only needed by `tpws`, the transparent-proxy
  alternative. The NFQUEUE path (`nfqws`) is the one this image supports.
- **Zapret itself** — it changes often (strategies rot as ISPs update DPI), so it
  is better installed and updated from its own releases than frozen into an
  image.

### The flowtable gate — the part that is actually hard

fw4 emits this into the forward chain, and the flowtable hooks `ingress`:

```
meta l4proto { tcp, udp } flow offload @ft;
```

Once a flow is offloaded its packets leave netfilter, so `nfqws` never sees the
TLS ClientHello and desync does nothing. Locally-originated connections skip the
flowtable, so a `curl` from the router keeps working and hides the bug — the
symptom reads as "zapret works on the router but not for clients".

Disabling offload fixes the bypass and costs this board almost everything:
measured from a wired client over four parallel streams, ~863 Mbps becomes
~229 Mbps. Being a networking device whose whole value is that PPE/WED fast path,
that is the wrong trade.

The fix is a packet-count gate on the offload rule:

```
meta l4proto { tcp, udp } ct original packets gt 9 flow offload @ft;
```

The first nine packets traverse netfilter (matching zapret's own
`ct original packets 1-9`), then the flow is handed to the flowtable and hardware
offload takes over. Same measurement with the gate: **~700 Mbps**, bypass still
working.

It ships as `files/etc/init.d/zapret-flowgate` at `START=18`, one step before
`firewall` at `S19`, and it patches the fw4 template idempotently. That ordering
matters twice: it must run before fw4 renders the ruleset, and it must exist
after a `firewall4` upgrade replaces the template. A `uci-defaults` hook
(`94-zapret-flowgate`) only enables the script — the script itself is what
re-applies the patch on every boot.

Verified end to end on the device: rebooted, the gate was back, `flags offload`
was present in the flowtable, `nfqws` was running with three queue rules, and
both the router-local and the forwarded path returned HTTP 200 for a domain that
was previously reset by DPI.

---

## 8. Carrier IPTV: a switch-level VLAN bridge, no kernel patch

Turkish ISPs deliver IPTV as a **second VLAN tagged on the same fibre** as the
internet, and the set-top box expects it untagged on a normal LAN socket. That
traffic must not be routed — it is a layer-2 pass-through, so it belongs in the
switch, not in the router's forwarding path. Full usage, verification and
caveats: [`IPTV.md`](IPTV.md).

### Why the reference port needed a patch and this one does not

`EmreYavuzalp/openwrt-tplink-ex20v` does the same job on the EN7528, which has an
**internal GSW and no external switch**. There is no DSA driver to hang this on,
so it patches `econet-eth` (`158-ex20v-internal-switch-vlan.patch`) to program
the switch VLAN table over MMIO, and exposes a `debugfs` knob to select the port
and VLAN at runtime.

The EX530v has an **MT7530 driven by DSA**, and the mainline `mt7530` driver
already implements `mt7530_port_vlan_filtering()`. So the same hardware result —
the IPTV VLAN exists only in the switch, with **no CPU port member** — comes
straight out of `/etc/config/network`. No kernel patch, no debugfs, nothing to
carry forward across kernel bumps.

### What was added

| File | What it does |
|---|---|
| `files/usr/sbin/iptv-apply` | `tivibu` (VLAN 55) / `tvplus` (VLAN 103) / `off` / `status`; rewrites the `br-lan` device and `bridge-vlan` sections |
| `files/etc/config/iptv` | remembers the chosen profile and port; default `none` |
| `files/etc/uci-defaults/98-iptv-reapply` | re-applies a saved profile after a config reset; does nothing if none was chosen |
| `ip-bridge` package | the `bridge` tool, needed to inspect and verify VLAN membership |

`ip-bridge` matters: without `bridge -c vlan show` there is no way to prove what
the switch actually programmed, which is the only check that counts here.

### The config it writes

```
VID 1    lan1, lan2              untagged, pvid   normal LAN
VID 100  wan                     untagged, pvid   internet (br-lan.100)
VID 103  wan (tagged)
         lan3 (untagged, pvid)                    IPTV to set-top box
         -- no br-lan host membership --
```

The interfaces move onto the VLAN devices (`network.lan.device='br-lan.1'`,
`network.wan.device='br-lan.100'`), and `wan6` follows `wan` — otherwise it keeps
pointing at a netdev that no longer exists. `iptv-apply` handles that detail;
hand-written configs usually miss it.

### Trade-offs and the honest caveat

- **One LAN socket is lost.** The chosen port (`lan3` by default) stops being a
  normal LAN port.
- **`wan` moves into the bridge.** The WAN interface is then expressed as
  `br-lan.100` rather than `wan`. USB tethering is unaffected — `usbwan` is a
  separate interface.
- **No offload interaction.** The IPTV stream never reaches the CPU, so PPE/WED
  settings do not apply to it.
- **Not verified against a real set-top box.** The VLAN model is standard DSA and
  the driver supports it, but the exact VLAN IDs, whether your ISP tags or
  untags, and whether `wan` needs `u*` or `t` all depend on the line. The numbers
  shipped are a starting point, not a promise.
- If your ONT already hands IPTV untagged on a dedicated port, none of this is
  needed.

---

## What is deliberately unchanged

- `target/linux/airoha/dts/en7523-tplink_ex530v_v1.dts` — upstream, byte-identical
- `openwrt/airoha-ex530v.diff` — applied verbatim, all 9 kernel patches + mt76 0302
  + mac80211 423
- `target/linux/airoha/en7523/config-6.18` — upstream patch content only; this
  fork adds **no** `CONFIG_EXTRA_FIRMWARE` (see below)
- All other `files/` entries

### On `CONFIG_EXTRA_FIRMWARE` / embedding NPU firmware

An earlier experiment embedded the NPU firmware into `vmlinux` via
`CONFIG_EXTRA_FIRMWARE` to fix `firmware: unavailable`. It was abandoned because
**the string was a false alarm**: the NPU firmware boots fine from the normal
`/lib/firmware/airoha/` path, and the debugfs status file simply cannot report a
version on EN7523. Do not re-add it without first reading `TESTING.md`.
