**English** · [Türkçe](USB-TETHERING.tr.md)

# USB tethering (share a phone's internet)

Plug a phone in over USB and share its internet through the router. Both Android
and iPhone are supported.

## How it works

When a phone is plugged into USB it presents itself as a **USB Ethernet
adapter**, and the kernel creates a network interface named `usb0`. This image
defines a DHCP client interface called `usbwan` on `usb0`; it comes up
automatically when the device appears.

| Phone | Driver | Kernel module |
|---|---|---|
| Android (RNDIS) | rndis_host | `kmod-usb-net-rndis` |
| Android (newer, NCM) | cdc_ncm | `kmod-usb-net-cdc-ncm` |
| Android (CDC-ECM) | cdc_ether | `kmod-usb-net-cdc-ether` |
| iPhone | ipheth | `kmod-usb-net-ipheth` |

For iPhone, `usbmuxd` runs as well and `libimobiledevice-utils` is installed —
needed for the phone to consider the computer "trusted".

## Priority / failover

Both WANs can have a default route; **metric** decides which one is used. Smaller
metric wins.

| Interface | Metric | When |
|---|---|---|
| `usbwan` (usb0) | 10 | phone plugged in |
| `wan` (wired) | 20 | no phone |

While the phone is plugged in, internet goes through it; unplug and it falls back
to the wired WAN. Both are in the same firewall zone (`wan`), so NAT and firewall
rules are shared.

## Usage

**Android**

1. On the phone: Settings → Network → Hotspot & tethering → turn on **USB tethering**
2. Plug the cable into the router
3. Within 10–20 seconds `usb0` appears and `usbwan` gets an IP over DHCP

**iPhone**

1. Plug the cable in
2. Accept the **"Trust This Computer"** prompt on the phone
3. Settings → Personal Hotspot → turn it on
4. `usb0` appears

If the trust prompt does not appear, or the link does not come up, on the router:

```sh
idevicepair pair
```

pairs the phone. Then try again.

## Checks

```sh
# did the interface appear
ip -br link show usb0

# did usbwan get an IP
ifstatus usbwan | grep -E 'up|address'

# which default route is active
ip route show default

# which WAN is in use
ubus call network.interface.usbwan status | grep -E 'up|address'
```

Expected: with the phone plugged in, `default via <phone-ip> dev usb0 metric 10`;
unplugged, `default via <modem-ip> dev ... metric 20`.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `usb0` never appears | phone did not switch USB mode | toggle tethering off/on on Android; accept trust on iPhone |
| `usb0` exists but no IP | phone is not handing out DHCP | check that tethering is actually on |
| `usb0` exists, has an IP, no internet | not in a firewall zone | check `uci show firewall.@zone` that `wan` includes `usbwan` |
| iPhone does not create `usb0` | not paired | `idevicepair pair`, accept the trust prompt |
| Internet still goes via the wired WAN | metric order wrong | `uci get network.usbwan.metric` → 10, `uci get network.wan.metric` → 20 |

Logs:

```sh
logread | grep -iE 'usb-tethering|usb0|usbwan'
logread | grep -i ipheth
```

## Manual setup (on an existing device, without reflashing)

This feature is baked into the image, but if the image you have predates it and
you do not want to reinstall, the same settings can be applied by hand:

```sh
uci set network.usbwan=interface
uci set network.usbwan.proto=dhcp
uci set network.usbwan.device=usb0
uci set network.usbwan.metric=10
uci set network.wan.metric=20
uci add_list firewall.@zone[1].network=usbwan
uci commit
```

Note: this only adds the settings. Kernel modules such as `kmod-usb-net-rndis`
and `kmod-usb-net-ipheth` **must be compiled into the image** — they cannot be
installed at runtime with `apk add`, because they are tied exactly to the kernel
version and there is no package feed for this target.
