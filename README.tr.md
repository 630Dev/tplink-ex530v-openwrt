[English](README.md) · **Türkçe**

# TP-Link EX530v için OpenWrt — genişletilmiş fork

[laserbirdx/tplink-ex530v-openwrt](https://github.com/laserbirdx/tplink-ex530v-openwrt)
üzerine kurulu bir fork. Upstream portu olduğu gibi koruyor, üzerine birkaç şey
ekliyor: güncel bir `bridger` pin'i, alt ağlar arası mDNS reflector, teşhis
araçları, USB tethering, çalışan HTTPS ve Terminal, operatör IPTV'si ve epey
zaman kaybettiren tuzakları anlatan yeni bir build dokümanı.

Upstream'in hiçbir dosyası yeniden yorumlanmadı, hiçbir davranışı değiştirilmedi.

> **Resmî değil.** Bu kart upstream OpenWrt'de yok. İlk kurulum için serial
> console şart. Öncesinde tam bir flash yedeği alın. Sorumluluk sizde.

---

## Donanım

Upstream portun dokümanından alındı
([laserbirdx/tplink-ex530v-openwrt](https://github.com/laserbirdx/tplink-ex530v-openwrt)).

| Bileşen | Detay |
|---|---|
| SoC | Airoha / EcoNet EN7523 (EN7562CT), çift çekirdek ARM, 32-bit ARMv7 modunda |
| RAM | 512 MiB (496 MiB kullanılabilir) |
| Flash | 512 MiB SPI-NAND, Micron MT29F4G01ABAFD (256 KiB silme bloğu, 4 KiB sayfa) |
| Wi-Fi | PCIe üzerinde MediaTek MT7916, 2.4 GHz + 5 GHz 802.11ax (`mt7915e`), 160 MHz'e kadar |
| Ethernet | 4× GbE: `lan1`, `lan2`, `lan3`, `wan` |
| USB | 1× USB portu |
| Seri | `ttyS0`, 115200 8N1, 3.3 V |
| Bootloader | vendor EcoNet U-Boot 2014 (`ECNT>` istemi), çift imaj (A/B) |
| Stok firmware | Linux 4.4.115, yalnızca slot A (slot B fabrikadan boş) |

MAC adresi `misc` bölümünden (`0x8f100`), MT7916 kalibrasyon verisi `misc` +
`0x100000` (4 KiB) adresinden okunuyor; yani cihaza özel hiçbir şeyin elle
kopyalanması gerekmiyor.

---

## Bu fork ne yapıyor

| # | Değişiklik | Sebep |
|---|-----------|-------|
| 1 | `bridger`, `2026.09.18~2a2d1261` sürümüne pinlendi | Upstream ağacı `2026-03-23` getiriyor. O sürüm kernel 6.18'de tc hardware counter'larını okuyamıyor — handle ile `GETTFILTER` `ENOENT` dönüyor. Flow'lar saniyede bir silinip yeniden kuruluyordu. |
| 2 | mDNS reflector (`avahi`, `umdns`) imaja gömüldü, config hazır | Router mode istemcileri ikinci bir subnet'e atıyor; bu da AirPrint, AirPlay, Chromecast ve HomeKit discovery'yi bozuyor. Reflector bunu geri getiriyor. |
| 3 | Teşhis ve tooling paketleri imaja girdi | `tc`, `tcpdump`, `ethtool`, `mtr`, `htop`, `nano`, `screen`, `tmux`, `dig`, `arp-scan`, `bridge` ve storage araçları. Router mode'daki bir cihazı feed olmadan debug edebilmek için. |
| 4 | USB tethering desteği | Android (RNDIS/NCM) ve iPhone (ipheth) telefonlar USB'ye takılınca `usb0` üzerinden otomatik WAN olur. Kablolu WAN'a göre öncelikli, çıkarınca geri döner. |
| 5 | HTTPS kutudan çıktığı gibi çalışıyor | `px5g-mbedtls` ilk boot'ta uhttpd sertifikasını üretiyor. Stok imaj 443'ü dinliyordu ama sertifika hiç oluşmadığı için port bağlantıyı reddediyordu. Sertifikalarda eşleşen `subjectAltName` var, çünkü tarayıcılar `CN` alanını yok sayıyor ve iframe içindeki Chromium SAN'sız sertifikayı geçmesine izin vermiyor. |
| 6 | LuCI Terminal çalışıyor | `ttyd`, libwebsockets 5.1 ile açılır açılmaz kapanıyordu (tek satırlık upstream bug) ve iframe'i `https://` sayfada `http://` olduğu için mixed content olarak bloklanıyordu. İkisi de düzeltildi. |
| 7 | Yerel `.apk` yükleme çalışıyor | LuCI'nin "Upload Package" özelliği yerel paketleri `UNTRUSTED signature` diye reddediyordu. |
| 8 | Operatör IPTV'si, tek komut | `iptv-apply tivibu` / `tvplus`, Tivibu (VLAN 55) veya Superonline TV+ (VLAN 103) için switch seviyesinde VLAN köprüsü kuruyor; kernel yaması yok. `docs/IPTV.tr.md`. |
| 9 | Zapret DPI atlatma / sansür bypass önkoşulları | Kernel modülleri (`kmod-nft-queue`, `kmod-nfnetlink-queue`) ve userspace lib'leri (`libnetfilter-queue1`, `coreutils`) imajda; böylece önceden derlenmiş `zapret` ve `luci-app-zapret` paketleri çalışırken kurulabiliyor. Ayrıca donanımsal offload'u kullanılabilir tutan bir flowtable kapısı: o olmadan offload edilen akışlar netfilter'ı atlıyor ve bypass LAN istemcileri için sessizce çalışmıyor. Bkz. `docs/ZAPRET.tr.md`. |
| 10 | Build dokümanı baştan yazıldı | `docs/BUILD.tr.md`. Yolda bizi yanlış yere yönlendiren üç ortam sorununu anlatıyor. |

Detaylı gerekçeler: [`docs/OUR-CHANGES.tr.md`](docs/OUR-CHANGES.tr.md).

---

## Hızlı başlangıç

```sh
# LuCI, HTTPS uzerinden (self-signed sertifikayi bir kez kabul edin)
https://192.168.1.1

# Terminal sekmesi kendi sertifikasini ayri kabul etmek istiyor:
https://192.168.1.1:7681

# telefonu WAN yapmak: takin ve tethering'i acin
# operator IPTV'si (Tivibu / Superonline TV+):
iptv-apply tivibu lan3
iptv-apply tvplus lan3
iptv-apply status
iptv-apply off
```

---

## Repo yapısı

```
README.tr.md                      bu dosya
CHANGELOG.tr.md                   kronolojik değişiklik listesi
openwrt/
  airoha-ex530v.diff           upstream port patch'i — DEĞİŞMEDİ, aynen uygulanır
  our-additions.diff           bu fork'un tek tracked source değişikliği (bridger pin)
  diffconfig                   release image'ları üretirken kullanılan tam .config
files/                         ilk boot varsayılanları, ağaç köküne kopyalanır
  etc/avahi/avahi-daemon.conf  mDNS reflector config (bu fork)
  etc/uci-defaults/94-zapret-flowgate  zapret flowtable kapısını etkinleştirir (bu fork)
  etc/uci-defaults/95-enable-avahi   ilk boot'ta avahi'yi aktive eder (bu fork)
  etc/uci-defaults/96-usb-tethering  USB tethering WAN'ı (bu fork)
  etc/uci-defaults/97-ttyd-ssl       ttyd sertifikası + ssl=1 (bu fork)
  etc/uci-defaults/98-iptv-reapply   reset sonrası IPTV profilini geri yükler (bu fork)
  etc/init.d/zapret-flowgate   flow offload'u N pakette kapılar (bu fork)
  etc/hotplug.d/net/40-usb-tethering telefon takılınca ifup (bu fork)
  etc/config/iptv              IPTV profil deposu, varsayılan 'none' (bu fork)
  usr/sbin/iptv-apply          tivibu / tvplus / off / status (bu fork)
  usr/libexec/package-manager-call   imzasız .apk yüklemeye izin verir (bu fork)
  etc/modules.conf             options mt7915e wed_enable=1 (upstream)
  etc/rc.local                 upstream ilk boot varsayılanları
  etc/board.d/02_network       upstream
  etc/hotplug.d/net/30-ex530v-flowtable   upstream
  etc/uci-defaults/90-ex530v-wed          upstream
  www/luci-static/.../25_storage.js       upstream
target/linux/airoha/dts/
  en7523-tplink_ex530v_v1.dts  upstream DTS — DEĞİŞMEDİ
docs/
  OUR-CHANGES.tr.md               ne değişti, neden
  BUILD.tr.md                     build rehberi + tuzaklar
  TESTING.tr.md                   gerçek donanımda ölçülenler
  ROUTER-MODE.tr.md               dumb AP vs router mode, config'lerle
  USB-TETHERING.tr.md             telefon internetini USB'den yansıtma
  IPTV.tr.md                      operatör IPTV'si (Tivibu / TV+), switch seviyesinde
  ZAPRET.tr.md                    DPI / sansür bypass (zapret) önkoşulları ve kurulumu
  u-boot.tr.md                    vendor U-Boot: slot seçimi, image header, boot flag
  wifi-offload.tr.md              Wi-Fi datapath (PPE/WDMA/WED) ve NPU bring-up
assets/
  uart.jpg                        UART pad'lerinin kart üzerindeki yeri
```

Her dokümanın aynı isim + `.tr.md` ile Türkçe eşi var; dosyaların başında dil
değiştirme bağlantısı bulunuyor.

Base tree bu repoda **yok**. Bu bir overlay repo — upstream ile aynı mantık.
Sirherobrine23 fork'unu pinlenmiş bir commit'te clone'layıp üstüne
uyguluyorsunuz.

---

## Seri konsol (UART)

<p align="center"><img src="assets/uart.jpg" alt="UART padleri" width="420" /></p>

**Stok kartta UART header yok.** Kartın kenarında, `C216`'nın yanında (`BOT`
tarafı) yalnızca dört adet delik (lehim pad'i) var. İki seçeneğiniz var:

- deliklere **4 pinli header lehimlemek**, veya
- **pogo pin** ile pad'lere bastırmak — lehim yok, ama kaymayacak şekilde
  sabitlemek gerekir (üçüncü bir el ya da kelepçe). Flash sırasında kayan bir
  pini tekrar oturtmak hoş olmuyor.

Fotoğraftaki gibi soldan sağa:

| Pin | Sinyal | Fotoğraftaki kablo |
|---|---|---|
| 1 | 3.3 V | bağlı değil |
| 2 | GND | sarı |
| 3 | RX | kırmızı |
| 4 | TX | turuncu |

115200 8N1, 3.3 V. 3.3 V pinini bağlamayın. Çıktı görmezseniz RX ve TX'i
yer değiştirin.

İlk kurulum için bu şart: stok U-Boot `tftpboot` / `bootm` komutlarını yalnızca
seri konsoldan kabul ediyor, yani `ECNT>` istemine ulaşmak için USB-TTL adaptör
(3.3 V) gerekiyor.

---

## İlk boot varsayılanları

| | Değer |
|---|---|
| **LAN** | **`192.168.1.1`**, DHCP server |
| **Login** | `root`, şifresiz |
| **Wi-Fi** | açık, `EX530v-OpenWrt-2G` / `EX530v-OpenWrt-5G` |
| **firewall** | flow offloading (software + hardware) açık |

Cihaz ağa bağlı değilken bu adreste açılır; WAN, Wi-Fi ve diğer her şeyi
kendiniz ayarlarsınız.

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
diyerek ölüyor. Sebebi ve diğer iki tuzak `docs/BUILD.tr.md` içinde.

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

Ölçümler ve detaylar: [`docs/TESTING.tr.md`](docs/TESTING.tr.md).

---

## Lisans

GPL-2.0, upstream OpenWrt ve Linux kernel ile aynı. Upstream portun telifi
yazarına ait; `LICENSE` ve upstream repo'ya bakın.
