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

## Flow offload: the failure that looks like "zapret is broken"

This is the trap on this board, and it is worth reading before anything else.

**Symptom:** zapret works when you test *from the router* (`curl` over SSH), but
clients behind it still get blocked. Or it works for the first request of a page
and then dies mid-session.

**Cause:** fw4 puts this in the forward chain:

```
meta l4proto { tcp, udp } flow offload @ft;
```

and the flowtable itself hooks `ingress`. Once a flow is offloaded, its packets
leave the normal netfilter path entirely — `nfqws` never receives the TLS
ClientHello, so there is nothing to desync. Connections originated by the router
itself do not take the flowtable path, which is why the local test keeps passing
and hides the problem.

**The usual advice is wrong for this hardware.** Disabling offload does make
zapret work, but it throws away the whole point of this SoC. Measured here over
four parallel streams from a wired client:

| Configuration | Throughput | Bypass works |
|---|---|---|
| offload on (hw), zapret off | ~863 Mbps | — |
| offload fully off, zapret on | ~229 Mbps | yes |
| **gated offload (this fork), zapret on** | **~700 Mbps** | **yes** |

**The fix** is to let the first packets of every connection traverse netfilter,
then hand the rest to the flowtable. Zapret only needs the handshake; bulk data
does not need to be inspected. One condition on the offload rule does it:

```
meta l4proto { tcp, udp } ct original packets gt 9 flow offload @ft;
```

This fork ships that as `/etc/init.d/zapret-flowgate` (START=18, so it runs
before `firewall` at S19). It patches the fw4 template idempotently, which means
it also puts the gate back after a `firewall4` upgrade replaces the template.
Verify it is in place with:

```sh
nft list ruleset | grep 'flow add'
# expect: meta l4proto { tcp, udp } ct original packets > 9 flow add @ft
```

The number 9 matches zapret's own queue rule (`ct original packets 1-9`). Leave
both alone unless you know why you are changing them.

If you would rather not gate and do not care about throughput, turning offload
off entirely is the simple old answer:

```sh
uci set firewall.@defaults[0].flow_offloading='0'
uci set firewall.@defaults[0].flow_offloading_hw='0'
uci commit firewall && /etc/init.d/firewall restart
```

## A strategy that is known to pass on a Turkish line

Not a universal value, but a useful starting point. `blockcheck.sh` on a Türk
Telekom fibre line passed this on HTTP, TLS 1.2 and TLS 1.3 at once:

```
--filter-tcp=80,443 <HOSTLIST> --dpi-desync=fake,split2 --dpi-desync-split-pos=2
  --dpi-desync-fooling=badseq --dpi-desync-badseq-increment=0
  --dpi-desync-autottl=-5 --dpi-desync-cutoff=n4 --dpi-desync-repeats=6
  --new --filter-udp=443 <HOSTLIST_NOAUTO> --dpi-desync=fake
  --dpi-desync-repeats=6
  --dpi-desync-fake-quic=/opt/zapret/files/fake/quic_initial_www_google_com.bin
```

That is the GoodbyeDPI `-5` preset translated: `-f 2 -e 2` → `split2` at
position 2, `--reverse-frag` → the `fake`+`split2` ordering, `--auto-ttl` →
`--dpi-desync-autottl=-5`, `--max-payload` → `--dpi-desync-cutoff`. The addition
is `--dpi-desync-fooling=badseq`, which is the equivalent of GoodbyeDPI's
`--wrong-seq` and does not depend on hop count, so it survives an ISP changing
its TTL handling.

## Caveats

- **Zapret cannot defeat IP-level blocks**, only DPI on the path. Sites blocked
  by address stay blocked. Tell the two apart before blaming the strategy: a
  blocked address usually hangs at connect, while an active DPI reset answers
  with a TCP RST within milliseconds. `curl -v` shows which.
- **Strategies rot.** ISPs change DPI; what works today may stop next month.
  Re-running `blockcheck.sh` is the normal maintenance step.
- **QUIC/UDP 443** often needs its own strategy (`--filter-udp=443`), which is
  why it is a separate `--new` block above.
- **Scope.** This page documents how to run Zapret on this router to get past
  DPI-based censorship. It is a third-party package; upstream support is at
  bol-van/zapret and remittor/zapret-openwrt. Rules that make it illegal in your
  country are your responsibility, not this repo's.
