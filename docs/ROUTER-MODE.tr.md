[English](ROUTER-MODE.md) · **Türkçe**

# Dumb AP mi, router mode mu

Aynı donanım, iki farklı rol. Sonuçlar ciddi biçimde farklı, o yüzden hangisini
istediğinize karar vermeden önce ikisini de bilmeniz gerekiyor.

> **Not:** imaj varsayılan adresi `192.168.1.1`'dir. Bu dokümanda geçen
> `192.168.2.0/24` **örnektir** — router mode'a geçerken sizin seçtiğiniz subnet.

| | Dumb AP (bridge) | Router mode (NAT + DHCP) |
|---|---|---|
| İstemci IP'leri | `192.168.1.x`, ana router ile aynı | `192.168.2.x`, AP'nin kendi subnet'i |
| Wi-Fi download | ~500 Mbps | **~850 Mbps** |
| WED hardware path | kullanılmıyor | **aktif** |
| NPU upload offload | aktif | aktif |
| AirPrint / AirPlay / Chromecast | sorunsuz | reflector gerekiyor |
| Çift NAT | yok | var (çoğu trafik için zararsız) |
| Port forwarding | sadece ana router'da | iki router'da da |

---

## Neden router mode daha hızlı

Dumb AP'de trafik **bridged**. bridger bu trafiği yazılımsal eBPF ile
yönlendiriyor, WED hardware path'ine hiç girmiyor (sebebi `TESTING.tr.md`'de,
`flow.c`'deki `!dev->br` koşulu).

Router mode'da trafik **routed**. netfilter flowtable devreye giriyor, PPE FOE
girdisi oluşuyor ve indirme yönünde `PPE → WDMA → WED` hardware yolu kullanılıyor.
Portun README'sindeki ~100 MB/s tam olarak bu yol.

Yani fark firmware'de değil, trafiğin hangi yoldan geçtiğinde.

---

## Router mode'a geçiş

AP'nin **WAN** portu ana router'ın LAN'ına takılı olmalı. PPPoE'ye gerek yok;
PPPoE'yi ana router yapıyor, bu AP sadece DHCP client oluyor.

```sh
# WAN ana router'dan DHCP ile IP alır
uci set network.wan.proto='dhcp'

# LAN yeni subnet'e taşınır
uci set network.lan.proto='static'
uci set network.lan.ipaddr='192.168.2.1'
uci set network.lan.netmask='255.255.255.0'

# kablosuz istemciler için DHCP
uci set dhcp.lan=dhcp
uci set dhcp.lan.start='100'
uci set dhcp.lan.limit='150'
uci set dhcp.lan.leasetime='12h'
uci set dhcp.lan.dhcpv6='server'
uci set dhcp.lan.ra='server'
uci set dhcp.lan.ra_management='1'

# firewall: WAN'da NAT, flow offload açık
uci set firewall.@zone[1].masq='1'
uci set firewall.@zone[1].mtu_fix='1'
uci set firewall.@defaults[0].flow_offloading='1'
uci set firewall.@defaults[0].flow_offloading_hw='1'

uci commit
/etc/init.d/network restart
/etc/init.d/firewall restart
```

Sonrasında:

- AP'nin WAN'ı ana router'dan bir IP alır (`192.168.1.x`)
- AP'nin LAN'ı `192.168.2.1` olur
- Kablosuz istemciler `192.168.2.x` alır
- WED + hardware flow offload aktif

### Doğrulama

Kablosuz bir istemciden:

```sh
iperf3 -c 192.168.2.1 -R -t 30 -P 5
```

`-R` önemli: reverse modda AP gönderiyor, yani **download** yönü ölçülüyor. Bu
WED yolunu test eden yön.

`~850 Mbps` görmelisiniz. Şu iki kontrol de işe yarar:

```sh
# flow offload gerçekten aktif mi
tc filter show dev eth0 ingress

# NPU hâlâ çalışıyor mu
dmesg | grep -c 'NPU CORE'
```

---

## mDNS reflector

Router mode'a geçince istemciler ayrı subnet'e düşüyor ve AirPrint, AirPlay,
Chromecast, HomeKit gibi şeyler kablosuzdan kabloluya çalışmıyor — multicast
subnet sınırını geçmiyor.

Bu fork'ta `avahi` reflector kurulu ve hazır:

```ini
[reflector]
enable-reflector=yes
reflect-ipv4=yes
```

İlk boot'ta `95-enable-avahi` script'i servisi aktive ediyor. Elle bir şey
yapmanız gerekmiyor.

Kontrol:

```sh
avahi-browse -art | head -40
logread | grep -i avahi
```

Çalışmıyorsa ilk bakılacak yer **üstteki router**. AP'nin WAN'ının takılı
olduğu portta multicast'i filtreliyorsa reflector da bir şey yapamaz.

---

## Geri dönüş

Router mode'dan dumb AP'ye dönmek isterseniz:

```sh
uci set network.lan.proto='dhcp'      # ya da ana router'ın dışında bir static IP
uci delete network.wan                 # WAN portunu bridge'e ekleyin veya boşta bırakın
uci set dhcp.lan.ignore='1'
uci commit network; uci commit dhcp
/etc/init.d/network restart
```

Ya da `sysupgrade -n` ile temiz bir kurulum yapıp `files/etc/rc.local`'un ilk
boot varsayılanlarını uygulamasına izin verin.

---

## Hangisini seçmeli

**Router mode**, eğer:
- ~850 Mbps istiyorsanız
- Çift NAT sizin için sorun değilse
- mDNS reflector yeterliyse (AirPrint/Chromecast çoğu durumda çalışır)

**Dumb AP**, eğer:
- Tek subnet, tek DHCP istiyorsanız
- Ana router'ın firewall'ı/QoS'u tüm cihazları kapsasın istiyorsanız
- ~500 Mbps yeterliyse
