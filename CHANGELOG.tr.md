[English](CHANGELOG.md) · **Türkçe**

# Changelog

Format: en son değişiklik en üstte. Sürüm numarası yok; bu bir overlay repo ve
`eca3d0b335` üzerine uygulanıyor.

---

## 2026-12-08

### Eklendi
- **Zapret için flowtable kapısı** (`files/etc/init.d/zapret-flowgate`,
  `files/etc/uci-defaults/94-zapret-flowgate`). fw4 bir akışı ilk paketinden
  itibaren offload ediyor ve flowtable `ingress`'e takılıyor; bu yüzden `nfqws`
  TLS ClientHello'yu hiç görmüyor ve **forward edilen** trafikte desync hiçbir
  şey yapmıyor — router'dan atılan `curl` ise çalışmaya devam edip bunu
  gizliyor. Offload'u kapatmak bypass'ı düzeltiyor ama bu kartı ~863'ten ~229
  Mbps'ye düşürüyor. Kapı, offload kuralına `ct original packets gt 9` ekliyor:
  ilk dokuz paket netfilter'dan geçiyor, gerisi offload'a giriyor. Ölçüm: ~700
  Mbps, bypass çalışıyor. Eski "donanımsal offload'u kapat" tavsiyesinin yerini
  aldı.
- **Zapret önkoşulları** (`docs/ZAPRET.md`): imaj artık
  [remittor/zapret-openwrt](https://github.com/remittor/zapret-openwrt)'un
  ihtiyaç duyduğu her şeyi taşıyor, böylece önceden derlenmiş `arm_cortex-a7`
  `.apk` çalışırken kurulabiliyor. Zapret, ISS seviyesindeki sansürü aşmak için
  bir DPI / sansür bypass aracı. OpenWrt paket ağacında yok, ama kernel
  bağımlılığı sonradan eklenemez; bu yüzden burada: `kmod-nft-queue` ve
  `kmod-nfnetlink-queue` (NFQUEUE), `libnetfilter-queue1`, `coreutils` ve
  `coreutils-sleep`/`-sort`, `gzip`.
- **Operatör IPTV dokümanı** (`docs/IPTV.md`): Tivibu (VLAN 55) ve Superonline
  TV+ (VLAN 103) WAN fiberinde etiketli geliyor ve set-top box'a tek bir LAN
  soketinden etiketisiz verilmesi gerekiyor. EX530v'de bu **kernel yaması
  gerektirmeyen switch seviyesinde bir VLAN köprüsü** — MT7530 DSA sürücüsü
  `vlan_filtering` uyguluyor, `/etc/config/network` içindeki `bridge-vlan`
  yeterli. EX20v referans portu kernel yaması + debugfs düğmesi gerektiriyordu
  çünkü EN7528'de DSA switch yok.
- `ip-bridge` paketi; VLAN üyeliğini görmek ve ayarlamak için kullanılan
  `bridge` aracı bununla geliyor.
- **LuCI'de HTTPS**: `px5g-mbedtls` artık imajda, böylece `uhttpd`'nin init
  script'i ilk boot'ta `/etc/uhttpd.crt` ve `/etc/uhttpd.key` üretebiliyor.
  Şimdiye kadar bunlar olmadan açılıyordu ve 443 portu bağlantıyı reddediyordu.
- **ttyd, HTTPS üzerinden**: `files/etc/uci-defaults/97-ttyd-ssl`, `px5g` ile
  PEM bir çift üretiyor, ttyd'yi buraya yönlendiriyor ve `ssl=1` yapıyor.
  LuCI'nin terminal sayfası iframe adresini ttyd'nin `ssl` ayarından kuruyor;
  `https://` bir sayfada `http://` iframe mixed content olarak bloklanıyordu —
  boş Terminal sayfasının sebebi buydu.
- Sertifikalar artık LAN adresiyle eşleşen bir `subjectAltName` taşıyor. Güncel
  tarayıcılar `CN` alanını yok sayıyor ve iframe içindeki Chromium "yine de
  devam et" butonu göstermiyor. Tekrarlanan SAN girdisi hiç olmamasından kötü:
  Firefox `MOZILLA_PKIX_ERROR_SELF_SIGNED_CERT` veriyor ve bu hatanın hiçbir
  şekilde geçersiz kılınmasına izin vermiyor. Adres başına bir SAN, LAN adresi
  bir kez, critical EKU yok. `https://<ip>:7681` adresinde sertifikayı bir kez
  kabul edin, Terminal sekmesi çalışır.
- `openwrt/patches/ttyd-110-run-libuv-loop-directly.patch`: libwebsockets 5.1
  ile ttyd 1.7.7 `Listening on port: 7681` yazıp `exit 0` yapıyor, LuCI bunu
  "connection refused" olarak gösteriyor. `lws_service()` foreign libuv loop
  üzerinde tek tur çalıştığı için doğrudan `uv_run()` çağrılıyor.
  Upstream'de `openwrt/packages#31418` (PR `#31426`).

### Kaldırıldı
- `mesh11sd` ve `wpad-mesh-mbedtls` artık config'te değil. 802.11s yalnızca iki
  OpenWrt düğümü arasında çalışıyor, test edecek ikinci düğüm yok ve 802.11s
  EasyMesh/Multi-AP ile (yani TP-Link'in konuştuğu protokolle) çalışmıyor.
  `hostapd-mbedtls` geri geldi.

### Değişti
- `docs/ZAPRET.md` ve Türkçe eşi artık paketin ne için olduğunu açıkça yazıyor:
  genel bir "DPI bypass" değil, ISS seviyesindeki DPI filtrelemesini ve sansürü
  atlatmak. Paket listesi gerçek v0.3.0 manifestine göre düzeltildi, `v0.2.2`
  iddiası `v0.3.0` yapıldı ve `kmod-nft-tproxy` imajda olmadığı için `tpws`
  kullanılamaz olarak işaretlendi.
- `docs/OUR-CHANGES.md` / `.tr.md` bir Zapret bölümü (7) ve bir IPTV bölümü (8)
  kazandı, böylece gerekçe diğer değişikliklerin yanında duruyor. Türkçe sayfa
  eksik olan USB tethering bölümünü de kazandı ve numaralandırma artık
  İngilizcesiyle aynı.
- `openwrt/diffconfig`, mevcut imajı üreten build ağacından yeniden üretildi;
  artık USB tethering ve ttyd paketlerini gerçekten içeriyor.
- Dokümanlar artık varsayılan olarak İngilizce. Her dokümanın `*.tr.md` ile
  Türkçe eşi ve başında tek tıkla dil değiştirme bağlantısı var. Buna
  `docs/u-boot.md` ve `docs/wifi-offload.md` de dahil.
- UART bölümü artık stok kartta **header olmadığını** söylüyor: pad'lere 4 pinli
  header lehimlenecek ya da pogo pin ile bastırılacak.

### Düzeltildi
- Release notlarında ve README'de "imaj varsayılanı LAN = 192.168.2.1" yazıyordu.
  Yanlıştı: imaj `02_network`'ten gelen standart OpenWrt varsayılanıyla
  **`192.168.1.1`** olarak açılıyor. `192.168.2.0/24` router mode'a geçerken
  kullanıcının seçtiği subnet, imajda tanımlı değil.
  - `README.tr.md` ve iki release notu sadeleştirildi: sadece "varsayılan adres
    192.168.1.1, gerisini kendiniz ayarlarsınız" yazıyor
  - `docs/ROUTER-MODE.tr.md`: tek satırlık not — `192.168.2.0/24` örnektir

### Eklendi
- **USB tethering**: telefonu USB ile bağlayınca internetini yansıtma
  - Android: `kmod-usb-net-rndis`, `kmod-usb-net-cdc-ncm`,
    `kmod-usb-net-cdc-ether`
  - iPhone: `kmod-usb-net-ipheth` + `usbmuxd` + `libimobiledevice-utils`
  - `files/etc/uci-defaults/96-usb-tethering`: `usb0` üzerinde DHCP client
    (`usbwan`, metric 10), kablolu `wan` metric 20'ye düşürülür, firewall `wan`
    zone'una eklenir
  - `files/etc/hotplug.d/net/40-usb-tethering`: `usb0` gelince `ifup`,
    çıkınca `ifdown`
  - `docs/USB-TETHERING.tr.md`: kullanım, kontrol komutları, sorun giderme
- `kmod-usb-acm`, `libimobiledevice`, `libusb-1.0`, `libusbmuxd` bağımlılıkları

### Notlar
- Bu modüller kernel sürümüne bağlı olduğu için imaja **derlenmeleri** gerekiyor;
  çalışırken `apk add` ile kurulamıyor (bu target için paket deposu yok).
- `usbmuxd` boot'ta `S94usbmuxd` ile otomatik başlıyor; iPhone'un bilgisayarı
  güvenilir sayması buna bağlı.

### Ölçümler (bu build)
- Kablolu: ~900 Mbps
- Wi-Fi upload: 519 Mbps, CPU %5–7 (spec: ~464 Mbps, %6)
- Wi-Fi download, router mode: ~850–860 Mbps
- Wi-Fi download, dumb AP: ~500 Mbps
- NPU: OpenNPU v8.0.0_KITE, 4/4 core self-test ok

---

## 2026-12-06

### Eklendi
- mDNS reflector: `avahi-dbus-daemon`, `avahi-utils`,
  `avahi-daemon-service-http`, `avahi-daemon-service-ssh`, `umdns`, `dbus`,
  `libdbus`
- `files/etc/avahi/avahi-daemon.conf` — reflector hazır, `allow-interfaces`
  iki subnet'i de kapsıyor
- `files/etc/uci-defaults/95-enable-avahi` — ilk boot'ta servisi aktive ediyor
- Teşhis paketleri: `tcpdump`, `ethtool`, `htop`, `mtr-nojson`, `bind-dig`,
  `arp-scan`, `usbutils`, `pciutils`, `ncdu`
- Shell araçları: `nano`, `screen`, `tmux`, `curl`, `wget-ssl`
- `tc-full`, `ip-full` — `tc filter show` feed olmadan çalışsın diye
- Storage: `block-mount`, `e2fsprogs`, `dosfstools`, `f2fs-tools`
- `dnsmasq-full`, `openssh-sftp-server`
- `luci-app-commands`, `luci-app-ttyd`
- `docs/ROUTER-MODE.tr.md` — iki mod karşılaştırması ve geçiş config'i

### Değişti
- `bridger`, `2026-09-18~2a2d1261` sürümüne pinlendi (önceki:
  `2026-03-23~de7e00a5`). Eski sürüm kernel 6.18'de hardware flow counter'larını
  okuyamıyordu; flow'lar her saniye silinip yeniden kuruluyordu.
  Ayrıntı: `docs/OUR-CHANGES.tr.md`
- Build dokümanı baştan yazıldı, üç ortam tuzağı eklendi
- README yeniden yazıldı

### Notlar
- `CONFIG_EXTRA_FIRMWARE` ile NPU firmware'ini kernel'e gömme denemesi
  bırakıldı. `firmware: unavailable` yanlış alarmdı; NPU firmware'i normal
  yoldan sorunsuz boot ediyor. `docs/TESTING.tr.md`'ye bakın.

### Ölçümler (bu build)
- Kablolu: ~900 Mbps
- Wi-Fi upload: 519 Mbps, CPU %5–7 (spec: ~464 Mbps, %6)
- Wi-Fi download, router mode: ~850 Mbps
- Wi-Fi download, dumb AP: ~500 Mbps
- NPU: OpenNPU v8.0.0_KITE, 4/4 core self-test ok

---

## 2026-12-03

### Eklendi
- `bridger` ve `iperf3` ilk kez imaja eklendi
- `docs/BUILD.tr.md` ilk hali

### Notlar
- Üç build ortamı sorunu bulundu ve dokümante edildi: root build,
  git worktree, gömülü fakeroot. Hiçbiri source ile ilgili değildi.
- İlk temiz build: `eca3d0b335`, kernel 6.18.55, `rc=0`.

---

## 2026-12-02

### Eklendi
- `bridger` ve dependency'leri (`kmod-sched-core`, `-act-vlan`, `-bpf`,
  `-flower`, `libbpf`, `libnl-tiny`, `libudebug`)
- `tc-bpf` (sadece doğrulama için, imaja girmedi)

### Notlar
- bridger'ın eski sürümünde hardware counter bug'ı tespit edildi:
  `Netlink error(-2): Filter with specified priority/protocol not found`,
  ardından `cur_packets=0` ve sürekli flow silme.
- `bridger_input` BPF programının altı bridge portuna da takıldığı doğrulandı
  (`cls_bpf` refcount 7).
- Bridged trafik için tc-flower kuralı üretilmediği tespit edildi — `flow.c`
  içindeki `!dev->br` koşulu yüzünden, tasarım gereği.
