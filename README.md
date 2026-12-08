# TP-Link EX530v için OpenWrt — genişletilmiş fork

[laserbirdx/tplink-ex530v-openwrt](https://github.com/laserbirdx/tplink-ex530v-openwrt)
üzerine kurulu bir fork. Upstream portu olduğu gibi koruyor, üzerine birkaç şey
ekliyor: güncel bir `bridger` pin'i, alt ağlar arası mDNS reflector, teşhis
araçları ve epey zaman kaybettiren tuzakları anlatan yeni bir build dokümanı.

Upstream'in hiçbir dosyası yeniden yorumlanmadı, hiçbir davranışı değiştirilmedi.

> **Resmî değil.** Bu kart upstream OpenWrt'de yok. İlk kurulum için serial
> console şart. Öncesinde tam bir flash yedeği alın. Sorumluluk sizde.

---

## Bu fork ne yapıyor

Dört şey. Fazlası yok.

| # | Değişiklik | Sebep |
|---|-----------|-------|
| 1 | `bridger`, `2026.09.18~2a2d1261` sürümüne pinlendi | Upstream ağacı `2026-03-23` getiriyor. O sürüm kernel 6.18'de tc hardware counter'larını okuyamıyor — handle ile `GETTFILTER` `ENOENT` dönüyor. Flow'lar saniyede bir silinip yeniden kuruluyordu. |
| 2 | mDNS reflector (`avahi`, `umdns`) imaja gömüldü, config hazır | Router mode istemcileri ikinci bir subnet'e atıyor; bu da AirPrint, AirPlay, Chromecast ve HomeKit discovery'yi bozuyor. Reflector bunu geri getiriyor. |
| 3 | Teşhis ve tooling paketleri imaja girdi | `tc`, `tcpdump`, `ethtool`, `mtr`, `htop`, `nano`, `screen`, `tmux`, `dig`, `arp-scan` ve storage araçları. Router mode'daki bir cihazı feed olmadan debug edebilmek için. |
| 4 | USB tethering desteği | Android (RNDIS/NCM) ve iPhone (ipheth) telefonlar USB'ye takılınca `usb0` üzerinden otomatik WAN olur. Kablolu WAN'a göre öncelikli, çıkarınca geri döner. |
| 5 | Build dokümanı baştan yazıldı | `docs/BUILD.md`. Yolda bizi yanlış yere yönlendiren üç ortam sorununu anlatıyor. |

Detaylı gerekçeler: [`docs/OUR-CHANGES.md`](docs/OUR-CHANGES.md).

---

## Repo yapısı

```
README.md                      bu dosya
CHANGELOG.md                   kronolojik değişiklik listesi
openwrt/
  airoha-ex530v.diff           upstream port patch'i — DEĞİŞMEDİ, aynen uygulanır
  our-additions.diff           bu fork'un tek tracked source değişikliği (bridger pin)
  diffconfig                   release image'ları üretirken kullanılan tam .config
files/                         ilk boot varsayılanları, ağaç köküne kopyalanır
  etc/avahi/avahi-daemon.conf  mDNS reflector config (bu fork)
  etc/uci-defaults/95-enable-avahi   ilk boot'ta avahi'yi aktive eder (bu fork)
  etc/modules.conf             options mt7915e wed_enable=1 (upstream)
  etc/rc.local                 upstream ilk boot varsayılanları
  etc/board.d/02_network       upstream
  etc/hotplug.d/net/30-ex530v-flowtable   upstream
  etc/uci-defaults/90-ex530v-wed          upstream
  etc/uci-defaults/96-usb-tethering        USB tethering WAN'ı (bu fork)
  etc/hotplug.d/net/40-usb-tethering       telefon takılınca ifup (bu fork)
  www/luci-static/.../25_storage.js       upstream
target/linux/airoha/dts/
  en7523-tplink_ex530v_v1.dts  upstream DTS — DEĞİŞMEDİ
docs/
  OUR-CHANGES.md               ne değişti, neden
  BUILD.md                     build rehberi + tuzaklar
  TESTING.md                   gerçek donanımda ölçülenler
  ROUTER-MODE.md               dumb AP vs router mode, config'lerle
  USB-TETHERING.md             telefon internetini USB'den yansıtma
```

Base tree bu repoda **yok**. Bu bir overlay repo — upstream ile aynı mantık.
Sirherobrine23 fork'unu pinlenmiş bir commit'te clone'layıp üstüne
uyguluyorsunuz.

---

## İlk boot varsayılanları

Bunlar imaja gömülü, portun `02_network` tanımından geliyor — OpenWrt'nin
standart varsayılanları:

| | Değer |
|---|---|
| **LAN** | `br-lan` = `lan1 lan2 lan3`, **`192.168.1.1`**, DHCP server |
| **WAN** | `wan` portu, DHCP client |
| **Login** | `root`, şifresiz |
| **Wi-Fi** | açık, `EX530v-OpenWrt-2G` / `EX530v-OpenWrt-5G` |
| **firewall** | flow offloading (software + hardware) açık |
| **USB tethering** | `usb0` = `usbwan` metric 10, kablolu `wan` metric 20 |

**`192.168.2.1` imajda tanımlı değil.** O, router mode'a geçerken sizin
`uci` ile kuracağınız bir örnektir; adımlar `docs/ROUTER-MODE.md` içinde.

Cihaz daha ilk boot'ta `192.168.1.1` + WAN DHCP olarak açıldığı için router gibi
davranır. Ana router'ınız da `192.168.1.0/24` kullanıyorsa çakışmaması için ya
dumb AP yapın ya da LAN'ı ayrı subnet'e çekin.

---

## Dört komutta build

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

Ubuntu 24.04'te `FAKEROOT=/usr/bin/fakeroot-sysv` kısmı **opsiyonel değil**.
Onsuz build packaging aşamasında `libfakeroot: connect: Connection refused`
diyerek ölüyor. Sebebi ve diğer iki tuzak `docs/BUILD.md` içinde.

Çıktı:

```
bin/targets/airoha/en7523/
  …-initramfs-kernel.bin        RAM'den boot (TFTP), flash'a yazmaz
  …-squashfs-sysupgrade.bin     kurulum / yükseltme
  …-squashfs-slotb-kernel.bin   slot B kernel, sysupgrade'in 1. parçası
  …-squashfs-rootfs.squashfs    rootfs, sysupgrade'in 2. parçası
```

---

## Kendi fork'un olarak yayınlama

Bu dizin zaten tek commit'lik bir git repo. GitHub'a atmak için:

```bash
# 1. GitHub'da boş bir repo aç, örn. <sen>/tplink-ex530v-openwrt
# 2. bu dizinden:
git remote add mine git@github.com:<sen>/tplink-ex530v-openwrt.git
git push -u mine main
```

GitHub'ın bunu gerçek bir *fork* gibi göstermesini ("forked from" yazısıyla)
istiyorsan önce web'den fork'la, sonra bu history'yi üstüne force-push et:

```bash
git remote add mine git@github.com:<sen>/tplink-ex530v-openwrt.git
git push -u --force mine main
```

---

## Gerçek donanımda durum

Kernel 6.18.55 çalışan bir EX530v v1 üzerinde doğrulandı:

| Özellik | Sonuç |
|---|---|
| Flash'tan boot, UBI rootfs + overlay | çalışıyor |
| Kablolu hız | ~900 Mbps |
| Wi-Fi upload (NPU → PPE) | 519 Mbps, CPU %5–7 |
| Wi-Fi download, **router mode** (PPE → WDMA → WED) | **~850 Mbps** |
| Wi-Fi download, dumb AP bridge mode | ~500 Mbps |
| NPU firmware | OpenNPU v8.0.0_KITE, 4/4 core self-test ok |
| Alt ağlar arası mDNS | avahi reflector, ilk boot'ta aktif |

Aynı sayıların peşine düşmeden önce bilmen gereken iki şey var:

- **Dumb AP bridge mode'da WED hardware path kullanılmıyor.** bridger yazılımsal
  bir eBPF redirect (`bridger_input`, altı bridge portunda da doğrulandı) takıyor
  ve bridged flow'lar için bilinçli olarak tc-flower kuralı üretmiyor — `flow.c`
  içindeki koşul `!dev->br`. Yani bridge mode CPU ile forward eden yazılım
  köprüsü, bu SoC'de de ~500 Mbps'de tavan yapıyor.
- **`/sys/kernel/debug/airoha_npu/status` içindeki `firmware: unavailable`
  NPU'nun patladığı anlamına gelmiyor.** EN7523 firmware'i `GET_NPU_VERSION`
  komutunu implement etmiyor, dolayısıyla status dosyası sürüm bildiremiyor ve
  hep bu yazıyı basıyor. Doğru kaynak NPU'nun kendi UART çıktısı:
  `NPU Version: OpenNPU v8.0.0_KITE` ve dört tane `self-test ok` satırı.

Ölçümler ve detaylar: [`docs/TESTING.md`](docs/TESTING.md).

---

## Lisans

GPL-2.0, upstream OpenWrt ve Linux kernel ile aynı. Upstream portun telifi
yazarına ait; `LICENSE` ve upstream repo'ya bakın.
