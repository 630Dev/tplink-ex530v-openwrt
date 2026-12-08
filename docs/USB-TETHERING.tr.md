[English](USB-TETHERING.md) · **Türkçe**

# USB tethering (telefon internetini yansıtma)

Telefonu USB ile bağlayıp internetini router üzerinden dağıtma. Android ve
iPhone ikisi de destekli.

## Nasıl çalışıyor

Telefon USB'ye takıldığında kendini bir **USB Ethernet adaptörü** gibi gösterir
ve kernel tarafında `usb0` adında bir ağ arayüzü belirir. Bu imajda `usb0`
üzerinde DHCP client olan `usbwan` arayüzü tanımlı; cihaz görününce otomatik
devreye giriyor.

| Telefon | Sürücü | Kernel modülü |
|---|---|---|
| Android (RNDIS) | rndis_host | `kmod-usb-net-rndis` |
| Android (yeni, NCM) | cdc_ncm | `kmod-usb-net-cdc-ncm` |
| Android (CDC-ECM) | cdc_ether | `kmod-usb-net-cdc-ether` |
| iPhone | ipheth | `kmod-usb-net-ipheth` |

iPhone için ek olarak `usbmuxd` çalışıyor ve `libimobiledevice-utils` kurulu —
telefonun bilgisayarı "güvenilir" sayması için gerekli.

## Öncelik / failover

İki WAN'ın da bir default route'u olabilir; hangisinin kullanılacağını **metric**
belirler. Küçük metric öncelikli.

| Arayüz | Metric | Ne zaman |
|---|---|---|
| `usbwan` (usb0) | 10 | telefon takılıyken |
| `wan` (kablolu) | 20 | telefon yokken |

Telefon takılıyken internet ondan gider; çıkarınca kablolu WAN'a döner. İkisi de
aynı firewall zone'unda (`wan`), yani NAT ve firewall kuralları ortak.

## Kullanım

**Android**

1. Telefonda: Ayarlar → Ağ → Hotspot ve tethering → **USB tethering** aç
2. Kabloyu router'a tak
3. 10–20 saniye içinde `usb0` belirir, `usbwan` DHCP ile IP alır

**iPhone**

1. Kabloyu tak
2. Telefonda çıkan **"Bu Bilgisayara Güven"** uyarısını onayla
3. Ayarlar → Kişisel Erişim Noktası → aç
4. `usb0` belirir

Güven uyarısı çıkmazsa veya bağlantı kurulmazsa, router'da:

```sh
idevicepair pair
```

komutu telefonu eşleştirir. Sonra tekrar dene.

## Kontrol

```sh
# arayüz geldi mi
ip -br link show usb0

# usbwan IP aldı mı
ifstatus usbwan | grep -E 'up|address'

# hangi default route aktif
ip route show default

# hangi WAN kullanılıyor
ubus call network.interface.usbwan status | grep -E 'up|address'
```

Beklenen: telefon takılıyken `default via <telefon-ip> dev usb0 metric 10`,
çıkarınca `default via <modem-ip> dev ... metric 20`.

## Sorun giderme

| Belirti | Sebep | Çözüm |
|---|---|---|
| `usb0` hiç çıkmıyor | telefon USB modunu değiştirmedi | Android'de tethering'i kapat-aç; iPhone'da güveni onayla |
| `usb0` var ama IP yok | telefon DHCP vermiyor | tethering gerçekten açık mı kontrol et |
| `usb0` var, IP var, internet yok | firewall zone'a eklenmemiş | `uci show firewall.@zone` ile `wan` zone'unda `usbwan` var mı bak |
| iPhone `usb0` çıkarmıyor | eşleşme yok | `idevicepair pair`, güven uyarısını onayla |
| İnternet kablolu WAN'dan gidiyor | metric sırası yanlış | `uci get network.usbwan.metric` → 10, `uci get network.wan.metric` → 20 |

Loglar:

```sh
logread | grep -iE 'usb-tethering|usb0|usbwan'
logread | grep -i ipheth
```

## Elle kurulum (mevcut cihazda, imajı yeniden kurmadan)

Bu özellik imaja gömülü, ama elinizdeki eski imajda yoksa ve yeniden kurmak
istemiyorsanız aynı ayarlar elle yapılabilir:

```sh
uci set network.usbwan=interface
uci set network.usbwan.proto=dhcp
uci set network.usbwan.device=usb0
uci set network.usbwan.metric=10
uci set network.wan.metric=20
uci add_list firewall.@zone[1].network=usbwan
uci commit
```

Not: bu yalnızca ayarları ekler. `kmod-usb-net-rndis`, `kmod-usb-net-ipheth` vb.
kernel modülleri **imajda derli olmalı** — çalışırken `apk add` ile kurulamaz,
çünkü kernel sürümüne birebir bağlılar ve bu target için paket deposu yok.
