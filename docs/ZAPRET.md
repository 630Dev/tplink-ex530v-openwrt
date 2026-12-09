**English** · [Türkçe](ZAPRET.tr.md)

# Zapret — DPI Bypass / Sansür Bypass on the EX530v

[Zapret](https://github.com/bol-van/zapret) is not a VPN. It does not change your
IP and does not hide your traffic — it rewrites packets so that deep packet
inspection cannot match its rules. Nothing is tunnelled, so there is no extra
latency and no remote server.

Its purpose is **bypassing ISP-level DPI filtering and censorship**: the kind of
interference that resets connections, drops a TLS ClientHello, rewrites DNS
answers or throttles specific services. Because the packets are reshaped rather
than tunnelled, the block never sees the pattern it is looking for, while the
destination server sees an ordinary connection.

This page covers running it on the EX530v for personal use on your own network.

## What the image already has

Zapret itself is **not** in the OpenWrt package tree; it comes from
[remittor/zapret-openwrt](https://github.com/remittor/zapret-openwrt) as a
prebuilt `.apk`. Everything it needs, however, must already be present, and the
kernel side cannot be added after the fact.

From v0.3.0 the image includes all of its dependencies:

| Package | Why |
|---|---|
| `kmod-nft-queue` (+ `kmod-nfnetlink-queue`) | NFQUEUE, how nfqws receives packets. **Kernel module — must be in the image.** |
| `libnetfilter-queue1` | userspace side of NFQUEUE |
| `coreutils`, `coreutils-sleep`, `coreutils-sort` | zapret's scripts use them |
| `gzip`, `curl` | config download/update |
| `nftables-json`, `kmod-nft-nat`, `kmod-nft-offload`, `libcap`, `zlib` | already present before |

The package manager will refuse to install zapret if any of these is missing, so
check the list before assuming something else is wrong.

## Install

The EX530v is `arm_cortex-a7`. Download the matching archive from the
[releases page](https://github.com/remittor/zapret-openwrt/releases) —
`zapret_v<version>_arm_cortex-a7.zip` — and take the two files from `apk/`:

```
zapret-<version>-r1.apk
luci-app-zapret-<version>-r1.apk
```

Then, on the device:

```sh
# core package first
apk add --allow-untrusted /tmp/zapret-<version>-r1.apk

# then the LuCI page
apk add --allow-untrusted /tmp/luci-app-zapret-<version>-r1.apk

# reload LuCI so Services → Zapret appears
/etc/init.d/rpcd restart
```

`--allow-untrusted` is required because the package is not signed by a key this
device trusts. This fork's LuCI already passes that flag for uploads, so the web
upload works too.

## Configure

`Services → Zapret` in LuCI. The important part is the **strategy** — the
argument string passed to `nfqws`. There is no universal value: it depends on
your ISP's DPI.

To find one:

```sh
cd /opt/zapret
./blockcheck.sh
```

It tests many strategies against a domain you give it and prints what works.
Expect it to take a few minutes. Then paste the winning arguments into the LuCI
page and press **Restart** — settings are not applied until you do.

Typical shape:

```
--filter-udp=443 --dpi-desync=fake --dpi-desync-repeats=6 <HOSTLIST> --new
--filter-tcp=80,443 --dpi-desync=fake,split2 --dpi-desync-ttl=4 <HOSTLIST>
```

`nfqws` is the general choice. `tpws` is a lighter alternative that works as a
transparent proxy; it needs `kmod-nft-tproxy`, which is **not** in this image, so
the NFQUEUE (`nfqws`) path is the one to use here.

## Check it is actually running

```sh
# service state
/etc/init.d/zapret status

# is nfqws alive
pgrep -af nfqws

# NFQUEUE rules present
nft list ruleset | grep -A5 queue

# counters moving while you browse
nft list ruleset | grep -E 'packets|bytes'
```

If `pgrep` is empty, `logread | grep -i zapret` says why — usually a strategy
syntax error or a missing queue number.

## Caveats

- **Zapret cannot defeat IP-level blocks**, only DPI on the path. Sites blocked
  by address stay blocked.
- **Strategies rot.** ISPs change DPI; what works today may stop next month.
  Re-running `blockcheck.sh` is the normal maintenance step.
- **QUIC/UDP 443** often needs its own strategy (`--filter-udp=443`).
- **Hardware offload interaction.** With `flow_offloading_hw` enabled, the first
  packets of a connection may bypass netfilter after the flow is offloaded, so
  desync stops applying. If zapret seems to work and then stop mid-session,
  disable hardware offload:
  ```sh
  uci set firewall.@defaults[0].flow_offloading_hw='0'
  uci commit firewall && /etc/init.d/firewall restart
  ```
  This costs some throughput. On this SoC software offload
  (`flow_offloading='1'`, hardware `0`) is the usual compromise.
- **Scope.** This page documents how to run Zapret on this router to get past
  DPI-based censorship. It is a third-party package; upstream support is at
  bol-van/zapret and remittor/zapret-openwrt. Rules that make it illegal in your
  country are your responsibility, not this repo's.
