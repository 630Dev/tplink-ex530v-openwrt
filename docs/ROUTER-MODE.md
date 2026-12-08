**English** · [Türkçe](ROUTER-MODE.tr.md)

# Dumb AP or router mode

Same hardware, two different roles. The results differ significantly, so you
should know both before deciding.

> **Note:** the image's default address is `192.168.1.1`. The `192.168.2.0/24`
> used in this document is an **example** — the subnet you pick when switching to
> router mode.

| | Dumb AP (bridge) | Router mode (NAT + DHCP) |
|---|---|---|
| Client IPs | `192.168.1.x`, same as main router | `192.168.2.x`, the AP's own subnet |
| Wi-Fi download | ~500 Mbps | **~850 Mbps** |
| WED hardware path | not used | **active** |
| NPU upload offload | active | active |
| AirPrint / AirPlay / Chromecast | works | needs a reflector |
| Double NAT | no | yes (harmless for most traffic) |
| Port forwarding | main router only | on both routers |

---

## Why router mode is faster

In a dumb AP the traffic is **bridged**. bridger forwards it with a software eBPF
program and never enters the WED hardware path (the reason is in
[`TESTING.md`](TESTING.md) — the `!dev->br` condition in `flow.c`).

In router mode the traffic is **routed**. The netfilter flowtable engages, a PPE
FOE entry is created, and the download direction uses the `PPE → WDMA → WED`
hardware path. That is exactly the ~100 MB/s in the port README.

So the difference is not firmware, it is which path the traffic takes.

---

## Switching to router mode

The AP's **WAN** port must be plugged into the main router's LAN. No PPPoE
needed; the main router does PPPoE, this AP just becomes a DHCP client.

```sh
# WAN gets an IP from the main router over DHCP
uci set network.wan.proto='dhcp'

# move LAN to a new subnet
uci set network.lan.proto='static'
uci set network.lan.ipaddr='192.168.2.1'
uci set network.lan.netmask='255.255.255.0'

# DHCP for wireless clients
uci set dhcp.lan=dhcp
uci set dhcp.lan.start='100'
uci set dhcp.lan.limit='150'
uci set dhcp.lan.leasetime='12h'
uci set dhcp.lan.dhcpv6='server'
uci set dhcp.lan.ra='server'
uci set dhcp.lan.ra_management='1'

# firewall: NAT on WAN, flow offload enabled
uci set firewall.@zone[1].masq='1'
uci set firewall.@zone[1].mtu_fix='1'
uci set firewall.@defaults[0].flow_offloading='1'
uci set firewall.@defaults[0].flow_offloading_hw='1'

uci commit
/etc/init.d/network restart
/etc/init.d/firewall restart
```

Afterwards:

- the AP's WAN gets an IP from the main router (`192.168.1.x`)
- the AP's LAN becomes `192.168.2.1`
- wireless clients get `192.168.2.x`
- WED + hardware flow offload are active

### Verification

From a wireless client:

```sh
iperf3 -c 192.168.2.1 -R -t 30 -P 5
```

`-R` matters: in reverse mode the AP sends, so the **download** direction is
measured. That is the direction that exercises the WED path.

You should see `~850 Mbps`. These two checks help too:

```sh
# is flow offload really active
tc filter show dev eth0 ingress

# is the NPU still running
dmesg | grep -c 'NPU CORE'
```

---

## mDNS reflector

Once you move to router mode, clients land on a separate subnet and AirPrint,
AirPlay, Chromecast and HomeKit stop working from wireless to wired — multicast
does not cross the subnet boundary.

This fork ships `avahi` as a reflector, ready to go:

```ini
[reflector]
enable-reflector=yes
reflect-ipv4=yes
```

The `95-enable-avahi` script enables the service on first boot. You do not have to
do anything manually.

Check:

```sh
avahi-browse -art | head -40
logread | grep -i avahi
```

If it does not work, the first place to look is the **upstream router**. If it
filters multicast on the port the AP's WAN is plugged into, the reflector cannot
do anything either.

---

## Going back

To go from router mode back to a dumb AP:

```sh
uci set network.lan.proto='dhcp'      # or a static IP outside the main router's subnet
uci delete network.wan                 # add the WAN port to the bridge, or leave it unused
uci set dhcp.lan.ignore='1'
uci commit network; uci commit dhcp
/etc/init.d/network restart
```

Or do a clean `sysupgrade -n` and let `files/etc/rc.local` apply the first-boot
defaults.

---

## Which to choose

**Router mode**, if:
- you want ~850 Mbps
- double NAT is fine for you
- the mDNS reflector is good enough (AirPrint/Chromecast work in most cases)

**Dumb AP**, if:
- you want one subnet and one DHCP
- the main router's firewall/QoS should cover every device
- ~500 Mbps is enough
