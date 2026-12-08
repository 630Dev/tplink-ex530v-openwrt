**English** · [Türkçe](IPTV.tr.md)

# Carrier IPTV (Tivibu / TV+) on the EX530v

Turkish ISPs deliver IPTV as a **second VLAN tagged on the same fibre** as the
internet. The set-top box expects it untagged on a normal LAN socket. The
router is not supposed to route this traffic at all — it is a layer-2 pass
through, and the cleanest place to do it is the switch.

This document explains how that works on the EX530v and gives a working uci
recipe. **Read "Caveats" before you change anything.**

## How the reference ports do it

`EmreYavuzalp/openwrt-tplink-ex20v` solves this for the EN7528 (internal GSW,
no external switch). It needs a **kernel patch** to `econet-eth`
(`158-ex20v-internal-switch-vlan.patch`) that programs the switch VLAN table
directly over MMIO, plus a `debugfs` knob:

```
echo "3 103" > /sys/kernel/debug/econet_ex20v/iptv   # LAN3, VLAN 103
echo 0      > /sys/kernel/debug/econet_ex20v/iptv   # off
```

Their `ex20v_iptv` uci config + init script persist that choice and re-apply it
at boot. It is a pure hardware bridge: the IPTV VLAN is deliberately **not**
given a CPU port member, so Linux never sees a single IPTV packet.

## Why the EX530v is easier

The EX530v has an **MT7530 switch driven by DSA**, and the mainline `mt7530`
driver implements `mt7530_port_vlan_filtering()`. So the same result — a
hardware VLAN bridge with no CPU involvement — can be produced entirely from
`/etc/config/network`, with **no kernel patch and no custom debugfs knob**.

The one missing piece was the `bridge` userspace tool: it ships as the
`ip-bridge` package, which was not in the image. It is included from v0.2.1
onward.

## VLAN numbers

These come from the ISPs, not from us. Confirm yours before trusting them.

| Service | Internet VLAN | IPTV VLAN |
|---|---|---|
| Türk Telekom (Tivibu) | 35 (where PPPoE is used) | **55** |
| Turkcell Superonline (TV+) | 2 | **103** |

If your ONT/modem already does the internet side, your WAN may simply be
untagged DHCP and only the IPTV VLAN is tagged.

## The easy way: `iptv-apply`

The image ships a small helper that writes the config below for you:

```sh
iptv-apply tivibu lan3     # Türk Telekom Tivibu, VLAN 55, on lan3
iptv-apply tvplus lan3     # Turkcell Superonline TV+, VLAN 103, on lan3
iptv-apply off             # back to three plain LAN ports
iptv-apply status          # what is configured, and what the switch has
```

It rewrites `/etc/config/network`, saves the choice in `/etc/config/iptv`, and
restarts networking. `lan3` is the default IPTV socket if you omit the port.

The rest of this page explains what it actually changes, how to verify it, and
what can go wrong — worth reading once before you trust it.

## The recipe (what `iptv-apply` writes)

Goal, in switch terms:

```
VID 1    lan1, lan2            untagged          normal LAN
VID 100  wan                   tagged to CPU     internet (WAN interface)
VID 103  wan (tagged)
         lan3 (untagged, pvid)                   IPTV to set-top box
         -- no CPU member --
```

`lan3` is sacrificed: it stops being a normal LAN port and becomes the IPTV
socket. That is the same trade the EX20v makes.

`/etc/config/network` (router mode, Superonline example — change the numbers
for Tivibu):

```
config device
	option name 'br-lan'
	option type 'bridge'
	list ports 'lan1'
	list ports 'lan2'
	list ports 'lan3'
	list ports 'wan'

config bridge-vlan
	option device 'br-lan'
	option vlan '1'
	list ports 'lan1:u*'
	list ports 'lan2:u*'

config bridge-vlan
	option device 'br-lan'
	option vlan '100'
	list ports 'wan:u*'

config bridge-vlan
	option device 'br-lan'
	option vlan '103'
	list ports 'wan:t'
	list ports 'lan3:u*'

config interface 'lan'
	option device 'br-lan.1'
	option proto 'static'
	option ipaddr '192.168.2.1'
	option netmask '255.255.255.0'

config interface 'wan'
	option device 'br-lan.100'
	option proto 'dhcp'
```

Notes on the syntax:

- `u*` = untagged, and `*` makes it the port's PVID for that VLAN.
- `t` = tagged.
- `lan3` appears **only** in VLAN 103. Do not also list it in VLAN 1, or the
  set-top box and your LAN end up on the same broadcast domain.
- VLAN 103 has no `br-lan` (host) membership, which is exactly what keeps the
  IPTV stream out of the CPU.

Then:

```sh
/etc/init.d/network restart
```

## Verification

```sh
# the VLAN table the switch actually has
bridge -c vlan show

# is lan3 in the IPTV VLAN only
bridge vlan show dev lan3

# CPU load while the set-top box is streaming: should stay flat
top -bn1 | head -12

# IPTV traffic must NOT appear on br-lan
tcpdump -i br-lan -c 20 -nn 'vlan 103'
```

If the IPTV VLAN had a CPU member you would see packets in that `tcpdump`. You
should see none — that is the whole point of doing this in the switch.

## Reverting

Put `lan3` back into VLAN 1 and drop the 103 block:

```sh
uci set network.@bridge-vlan[2]='bridge-vlan'   # or delete the section
uci delete network.@bridge-vlan[2]
uci set network.@bridge-vlan[0].ports='lan1:u* lan2:u* lan3:u*'
uci commit network
/etc/init.d/network restart
```

Or simply `sysupgrade` without `-n` over a config you kept a copy of.

## Caveats

- **This has not been tested against a real set-top box.** The VLAN model is
  standard DSA and the driver supports it, but the exact VLAN IDs, whether the
  ISP tags or untags, and whether `wan` needs `u*` or `t` all depend on your
  line. Treat the numbers above as a starting point.
- **Router mode restructure.** Moving `wan` into `br-lan` changes how the WAN
  interface is expressed (`br-lan.100` instead of `wan`). If you also use USB
  tethering, leave `usbwan` alone — it is a separate interface and unaffected.
- **One LAN socket is lost.** `lan3` becomes the IPTV port.
- **No hardware offload for the IPTV stream is needed** — it never reaches the
  CPU, so PPE/WED settings do not matter for it.
- If your ONT already hands IPTV untagged on a dedicated port, you do not need
  any of this: just plug the set-top box into that port.
