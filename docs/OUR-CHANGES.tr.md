[English](OUR-CHANGES.md) · **Türkçe**

# Ne değişti, neden

Base: `sirherobrine23.com.br/airoha/openwrt`, commit `eca3d0b335` (2026-11-19,
kernel 6.18.55).
Port: `laserbirdx/tplink-ex530v-openwrt`, aynen uygulandı.

Aşağıdaki her şey **ekleme**. Upstream dosyalarının içeriği yeniden
yorumlanmadı.

---

## 1. `bridger` pin'i

`package/network/services/bridger/Makefile`:

```diff
-PKG_SOURCE_DATE:=2026-03-23
-PKG_SOURCE_VERSION:=de7e00a5a673fdda38d3326b624c45facc6245d2
-PKG_MIRROR_HASH:=480047262ad886699f8abd8b25a8c292b190648d0098d207c2d1e260d0e97ab2
+PKG_SOURCE_DATE:=2026-09-18
+PKG_SOURCE_VERSION:=2a2d1261d12e3054b9e3f9e134f51048bb1ba1ad
+PKG_MIRROR_HASH:=a87c8620ff83d8a1a96b2dba5ef248a3b0ea9c4ea5cac206c05b9c7232c37320
```

Fork'taki tek tracked source değişikliği bu, ve asıl önemli olan da bu.

### Sorun neydi

Base ağaçtaki pin `de7e00a5` (2026-03-23). `nl.c` içinde hardware flow
counter'ları şöyle okunuyordu:

```c
msg = bridger_nl_flow_offload_msg(flow, flow->offload_ifindex, RTM_GETTFILTER);
nl_send_auto_complete(cmd_sock, msg);
nl_wait_for_ack(cmd_sock);          /* <- 6.18'de ENOENT */
```

`NLM_F_DUMP` olmadan handle ile yapılan `GETTFILTER`, bu kernelde `ENOENT`
dönüyor. Donanımda gözlediğimiz sonuçlar:

- `cur_packets` hep `0` kaldı
- her flow boşta görünüp 30 güncelleme sonrası silindi
- bir sonraki pakette yeniden kuruldu, sonsuza kadar
- hardware offload girdileri hiç kalıcı olmadı

`bridger -d` çıktısındaki imza şuydu:

```
bridge_nl_error_cb(916) Netlink error(-2): Filter with specified priority/protocol not found
flow_debug_msg(37) Update flow ... cur_packets=0 avg_packets=0 idle=0
flow_debug_msg(37) Update flow ... cur_packets=0 avg_packets=0 idle=1
```

### Düzeltme

`2a2d1261`, handle ile okumayı dump'a çeviriyor ve stat'ları doğru ayrıştırıyor:

```c
msg = nlmsg_alloc_simple(RTM_GETTFILTER, NLM_F_REQUEST | NLM_F_DUMP);
```

`TCA_ACT_STATS` / `TCA_STATS_PKT64` alanları `bridger_nl_cmd_cb()` içinde
okunuyor.

### Neden bu commit

Upstream OpenWrt da aynı paket için bu sürümü pinliyor; yani bu paket düzeni,
libbpf 1.7 ve bu `kmod-sched-*` paketleriyle derlendiği bilinen bir sürüm. Daha
yeni commit'ler var (`mat_status` ekleyenler), ama bridge acceleration için
gerekmiyorlar ve test edilmiş konfigürasyondan uzaklaştırıyorlar.

### Doğru binary'nin girdiğini doğrulama

Manifest'e tek başına güvenmeyin, rootfs'i çıkarıp bakın:

```sh
strings usr/sbin/bridger | grep -c nl_geterror        # yeni build'de >= 1
```

`nl_geterror` sadece yeni kaynakta var.

---

## 2. Alt ağlar arası mDNS

### Neden

**Dumb AP** modunda istemciler ana router'ın subnet'ini paylaşıyor, mDNS
kendiliğinden çalışıyor.

**Router** modunda — WED hardware path'i ve ~850 Mbps'yi açan mod — AP kablosuz
istemcileri kendi subnet'ine alıyor (`192.168.1.0/24` arkasında
`192.168.2.0/24`). Multicast o sınırı geçmiyor, dolayısıyla kablosuz
istemcilerden şunlar çalışmıyor:

- AirPrint
- AirPlay / Chromecast
- HomeKit
- genel olarak `_ipp._tcp`, `_raop._tcp`, `_googlecast._tcp`, `_hap._tcp`

### Ne eklendi

`files/etc/avahi/avahi-daemon.conf`:

```ini
[server]
host-name=ex530v-ap
domain-name=local
use-ipv4=yes
use-ipv6=no
enable-dbus=yes
allow-interfaces=br-lan,br-wan,wan,lan1,lan2,lan3

[publish]
publish-addresses=yes
publish-hinfo=no
publish-workstation=no
publish-domain=yes
publish-dns-sd=yes

[reflector]
enable-reflector=yes
reflect-ipv4=yes
reflect-ipv6=no
```

`files/etc/uci-defaults/95-enable-avahi`:

```sh
#!/bin/sh
[ -x /etc/init.d/avahi-daemon ] && /etc/init.d/avahi-daemon enable
exit 0
```

Paketler: `avahi-dbus-daemon`, `avahi-utils`, `avahi-daemon-service-http`,
`avahi-daemon-service-ssh`, `umdns`, `dbus`, `libdbus`.

`umdns` OpenWrt'nin kendi hafif mDNS responder'ı; yedek olarak ve `_ssh._tcp`
yayını için duruyor. Reflector'lık yapan `avahi`.

### Notlar

- IPv6 reflection bilinçli kapalı. `use-ipv6=yes` / `reflect-ipv6=yes`
  ikilisini ancak IPv4 yolu doğrulandıktan sonra açın, yoksa hata ayıklaması
  zorlaşıyor.
- Reflector iki tarafta da multicast görmek zorunda. Router mode'da discovery
  hâlâ çalışmıyorsa olağan sebep, **üstteki** router'ın AP'nin WAN'ının takılı
  olduğu portta multicast'i filtrelemesi.

### Doğrulama

```sh
# AP üzerinde
avahi-browse -art | head -40
logread | grep -i avahi
```

Sonra kablosuz bir cihazdan kablolu Apple TV'ye AirPlay deneyin.

---

## 3. Teşhis ve tooling paketleri

Hepsi imajın içinde, böylece router mode'daki bir cihazı feed olmadan debug
edebiliyorsunuz.

| Grup | Paketler |
|---|---|
| Ağ teşhisi | `tcpdump`, `ethtool`, `mtr-nojson`, `bind-dig`, `arp-scan` |
| Süreç/sistem | `htop`, `ncdu`, `usbutils`, `pciutils` |
| Shell | `nano`, `screen`, `tmux`, `curl`, `wget-ssl` |
| Traffic control | `tc-full`, `ip-full` |
| Storage | `block-mount`, `e2fsprogs`, `dosfstools`, `f2fs-tools` |
| DNS/DHCP | `dnsmasq-full` |
| SSH | `openssh-sftp-server` |
| LuCI | `luci-app-commands`, `luci-app-ttyd` |
| Derin debug | `bridger`, `iperf3` (+ bridger'ın dependency'lerinden 4 `kmod-sched-*`) |

`tc-full` özellikle önemli: `tc filter show dev X ingress`, bridger'ın BPF
programlarını gerçekten takıp takmadığını ve flower kurallarının hardware'de
olup olmadığını görmenin yolu. `tc` olmayan bir build, bridge yolu bozukmuş gibi
gösteriyor — değil.

`ip-full` tam `ip`'yi `-s -s` link istatistikleriyle veriyor.

### Maliyet

İmaj ~9.6 MB'tan ~17 MB sysupgrade'e çıkıyor. 512 MB flash'lı bir cihaz için
sorun değil.

---

## 4. USB tethering

USB portuna takılan telefon WAN olur.

| Telefon | Kernel modülü |
|---|---|
| Android (RNDIS) | `kmod-usb-net-rndis` |
| Android (NCM) | `kmod-usb-net-cdc-ncm` |
| Android (ECM) | `kmod-usb-net-cdc-ether` |
| iPhone | `kmod-usb-net-ipheth` |

Ayrıca iPhone'un güven el sıkışması için `usbmuxd` ve `libimobiledevice-utils`.

`files/etc/uci-defaults/96-usb-tethering`, `usb0` üzerinde bir DHCP client
oluşturuyor (`usbwan`, metric 10), kablolu WAN'ı metric 20'ye indiriyor ve
`usbwan`'ı `wan` firewall zone'una ekliyor.
`files/etc/hotplug.d/net/40-usb-tethering`, `usb0` göründüğünde `ifup`, kablo
çekildiğinde `ifdown` çağırıyor.

Detaylar: [`USB-TETHERING.tr.md`](USB-TETHERING.tr.md).

Bunlar kernel modülü, dolayısıyla imaja derlenmek zorunda; çalışırken kurulamaz
(hedefin paket feed'i yok).

---

## 5. Build dokümanı

Bkz. [`BUILD.tr.md`](BUILD.tr.md). Üç ortam sorunu için yazıldı, çünkü her biri
nedeninden başka bir yere işaret eden hata üretiyor:

1. root olarak `make` → `tools/tar`, `you should not run configure as root`
2. git **worktree** → `apk`, `base-files`'ı `package version is invalid` diye reddediyor
3. Ubuntu 24.04'ün gömülü fakeroot'u → her paralellikte
   `libfakeroot: connect: Connection refused`

Özellikle 2 ve 3 source bug'ı gibi görünüyor, değil.

---

## 6. LuCI Terminal: ttyd, HTTPS üzerinden

Stok imajda iki belirti var:

1. LuCI'ye yalnızca HTTP ile erişiliyor — `https://192.168.1.1` bağlantıyı reddediyor.
2. `Services → Terminal` **"connection refused"** veriyor.

### Eksik sertifika

`uhttpd` yapılandırmasında `listen_https 0.0.0.0:443` var ama `/etc/uhttpd.crt`
ve `/etc/uhttpd.key` dosyaları yok. `uhttpd`'nin init script'i bu dosyaları
yalnızca `/usr/sbin/px5g` (veya `/usr/bin/openssl`) varsa üretiyor; ikisi de
imajda değildi. Yani uhttpd sessizce HTTPS olmadan açılıyordu.

Çözüm: `px5g-mbedtls` artık paket. İlk boot'ta init script `/etc/uhttpd.crt` ve
`/etc/uhttpd.key` dosyalarını (uhttpd'nin beklediği gibi DER formatında) üretiyor
ve uhttpd `-C`/`-K` ile açılıyor.

### Terminal neden boş kalıyor

LuCI'nin terminal sayfası ttyd'yi bir iframe içine gömüyor ve adresi şöyle
kuruyor:

```js
src: url || ((ssl === '1' ? 'https' : 'http') + '://'
             + window.location.hostname + ':' + port)
```

ttyd'nin `ssl` ayarı olmadığı için iframe `http://…:7681` oluyor, LuCI ise
`https://` üzerinde çalışıyor. Tarayıcı bunu mixed content olarak bloke ediyor
ve sayfa boş kalıyor.

Çözüm: `files/etc/uci-defaults/97-ttyd-ssl`, `px5g` ile PEM bir çift üretiyor
(`-der` verilmiyor, böylece uhttpd'nin DER'inin aksine PEM oluyor), ttyd'yi
buraya yönlendiriyor ve `ssl=1` yapıyor. LuCI artık `https://…:7681` iframe'i
kuruyor.

### Sertifikanın kullanılabilir bir SAN'ı olmalı

Yanlış yapılırsa bir öğleden sonraya mal olan kısım burası. Tarayıcılar artık
`CN` alanına bakmıyor, yalnızca `subjectAltName`'e bakıyor. Üstelik **iframe**
içindeki Chromium "yine de devam et" butonu göstermiyor; tarayıcının
sevmediği bir sertifika, Terminal sekmesini çıkışı olmayan bir hata sayfasına
çeviriyor.

Sırayla üç deneme:

| Deneme | Sonuç |
|---|---|
| hiç SAN yok (`px5g` `-addext` olmadan) | Chromium reddediyor; Firefox yalnızca üst düzey gezinmede geçici izin veriyor |
| SAN var, ama LAN IP iki kez yazılmış | Firefox: `MOZILLA_PKIX_ERROR_SELF_SIGNED_CERT` — bu hata ailesinde **hiç** izin butonu yok |
| adres başına bir SAN, LAN IP bir kez, EKU yok | Edge ve Firefox tek tıkla kabul ediyor |

`px5g` bir `-addext` içinde **tek girdi** kabul ediyor (`give one
subjectAltName entry per -addext`), ama tekrarlanan flag'ler birikiyor; temiz
yol, adres başına bir flag vermek. Ayrıca `extendedKeyUsage` alanını `critical`
olarak işaretliyor; düz bir TLS sunucusu EKU'ya hiç ihtiyaç duymuyor ve critical
bayrağı reddedilmek için ikinci bir yol daha açıyor.

İki sertifika da `network.lan.ipaddr` değiştiğinde yeniden üretiliyor (hangi
adres için üretildiğini bir damga dosyası tutuyor), böylece SAN kullanıcının
girdiği adresle eşleşmeye devam ediyor.

**Tarayıcı başına tek seferlik adım:** `https://<lan-ip>:7681` adresini aç,
sertifikayı bir kez kabul et. Sonrasında Terminal sekmesi sessizce yükleniyor,
çünkü iframe aynı origin'de.

### ttyd neden hemen kapanıyordu (upstream bug)

`libwebsockets 5.1.0` ile ttyd 1.7.7 `Listening on port: 7681` yazıp anında
`exit 0` yapıyor. `src/server.c` şunu çağırıyor:

```c
lws_service(context, 0);
```

Foreign libuv loop üzerinde lws 5.1 burada bloklamak yerine tek bir döngü turu
çalıştırıyor, dolayısıyla ttyd doğrudan `lws_context_destroy()`'a düşüyor.

Çözüm: `openwrt/patches/ttyd-110-run-libuv-loop-directly.patch` döngüyü doğrudan
çalıştırıyor; FreeBSD ports ve upstream ttyd de bunu yapıyor:

```diff
-  lws_service(context, 0);
+  uv_run(server->loop, UV_RUN_DEFAULT);
```

Upstream'de `openwrt/packages#31418` olarak kayıtlı; bir PR da var (`#31426`).

### Kullanılmayan yol: reverse proxy

uhttpd altında reverse proxy de mixed content'i çözerdi, ama ttyd'nin WebSocket
yükseltmesi ek proxy yapılandırması istiyor. ttyd'nin kendi TLS'i daha az
hareketli parça demek.

---

## 7. Zapret önkoşulları: DPI / sansür bypass için NFQUEUE

Zapret, ISS seviyesindeki DPI filtrelemesini ve sansürü atlatan üçüncü taraf bir
paket: hiçbir şeyi tünellemeden paketleri yeniden yazıyor, böylece orta kutu
kendi kurallarıyla eşleştiremiyor. Kullanım: [`ZAPRET.tr.md`](ZAPRET.tr.md).

Bu fork Zapret'i **kurulu getirmiyor**. Sonradan kurulamayan parçayı getiriyor.
Hedefin paket feed'i yok ve `nfqws` kernel modüllerine ihtiyaç duyuyor; kernel
modülleri de tam kernel derlemesine bağlı. Çalışırken kurmaya kalkarsanız ABI
uyuşmazlığı alırsınız, çalışan bir kuyruk değil.

| Paket | Neden burada |
|---|---|
| `kmod-nft-queue` | nftables `queue` target'ı — `nfqws` paketleri böyle alıyor |
| `kmod-nfnetlink-queue` | netlink taşıması |
| `libnetfilter-queue1` | NFQUEUE'nun kullanıcı tarafı |
| `coreutils`, `coreutils-sleep`, `coreutils-sort` | zapret scriptleri bunları çağırıyor |
| `gzip`, `curl` | config indirme ve güncelleme |

`nftables-json`, `kmod-nft-nat`, `kmod-nft-offload`, `libcap` ve `zlib` zaten
imajdaydı.

### Kurulum

`remittor/zapret-openwrt` `arm_cortex-a7` derlemeleri yayınlıyor. Release'in
`apk/` dizininden `zapret-<ver>-r1.apk` ve `luci-app-zapret-<ver>-r1.apk`
dosyalarını alın ve:

```sh
apk add --allow-untrusted /tmp/zapret-<ver>-r1.apk
apk add --allow-untrusted /tmp/luci-app-zapret-<ver>-r1.apk
/etc/init.d/rpcd restart
```

`--allow-untrusted` gerekiyor çünkü paket bu sistemin güvendiği bir anahtarla
imzalanmamış. `files/usr/libexec/package-manager-call` bu bayrağı LuCI
yüklemelerinde zaten geçiyor, yani web'deki "Upload Package" diyalogu da çalışır.

### İşin tamamı strateji

`nfqws` ancak argüman dizisi kadar iyi. Evrensel bir değer yok; ISS'nin DPI'ına
bağlı. `/opt/zapret` içindeki `blockcheck.sh` bir strateji matrisini dener ve
geçenleri yazar:

```sh
cd /opt/zapret && ./blockcheck.sh
```

Kazananı LuCI → Services → Zapret'e yapıştırın ve Restart'a basın. O ana kadar
ayarlar uygulanmaz.

### Bilinçli olarak dahil edilmeyenler

- **`kmod-nft-tproxy`** — yalnızca `tpws` (şeffaf proxy alternatifi) için gerekli.
  Bu imajın desteklediği yol NFQUEUE (`nfqws`).
- **Zapret'in kendisi** — sık değişiyor (ISS'ler DPI'ı güncelledikçe stratejiler
  eskiyor), bu yüzden imaja dondurmak yerine kendi release'lerinden kurmak ve
  güncellemek daha doğru.

### Asıl zor kısım: flowtable kapısı

fw4 bunu forward zincirine koyuyor ve flowtable `ingress`'e takılıyor:

```
meta l4proto { tcp, udp } flow offload @ft;
```

Bir akış offload edilince paketleri netfilter'dan çıkıyor, dolayısıyla `nfqws`
TLS ClientHello'yu hiç görmüyor ve desync hiçbir şey yapmıyor. Router'ın kendi
başlattığı bağlantılar flowtable'a girmiyor; bu yüzden router'dan atılan `curl`
çalışmaya devam edip hatayı gizliyor — belirti "zapret router'da çalışıyor ama
istemcilerde çalışmıyor" diye okunuyor.

Offload'u kapatmak bypass'ı düzeltiyor ama bu karta neredeyse her şeye mal
oluyor: kablolu istemciden dört paralel akışla ölçüldüğünde ~863 Mbps, ~229
Mbps'ye düşüyor. Bütün değeri PPE/WED hızlı yolu olan bir ağ cihazında bu yanlış
takas.

Çözüm, offload kuralına paket sayısı kapısı koymak:

```
meta l4proto { tcp, udp } ct original packets gt 9 flow offload @ft;
```

İlk dokuz paket netfilter'dan geçiyor (zapret'in kendi `ct original packets 1-9`
kuralıyla eşleşiyor), sonra akış flowtable'a devrediliyor ve donanımsal offload
devralıyor. Kapıyla aynı ölçüm: **~700 Mbps**, bypass hâlâ çalışıyor.

`files/etc/init.d/zapret-flowgate` olarak `START=18` ile geliyor, yani
`firewall`'ın `S19`'undan bir adım önce, ve fw4 şablonunu idempotent biçimde
yamalıyor. Bu sıralama iki kez önemli: fw4 ruleset'i üretmeden önce çalışmalı ve
`firewall4` güncellemesi şablonu değiştirdikten sonra da var olmalı.
`uci-defaults` kancası (`94-zapret-flowgate`) yalnızca script'i etkinleştiriyor —
yamayı her boot'ta yeniden uygulayan şey script'in kendisi.

Cihazda uçtan uca doğrulandı: yeniden başlatıldı, kapı geri geldi, flowtable'da
`flags offload` vardı, `nfqws` üç kuyruk kuralıyla çalışıyordu ve hem
router-yerel hem forward yolu, DPI tarafından daha önce sıfırlanan bir alan adı
için HTTP 200 döndü.

---

## 8. Operatör IPTV'si: switch seviyesinde VLAN köprüsü, kernel yaması yok

Türk ISS'leri IPTV'yi **internetle aynı fiberde ikinci bir VLAN** olarak
etiketleyip gönderiyor; set-top box ise bunu sıradan bir LAN soketinde
etiketisiz bekliyor. Bu trafik yönlendirilmemeli — katman-2 geçiş, dolayısıyla
yeri switch, router'ın forward yolculuğu değil. Kullanım, doğrulama ve uyarılar:
[`IPTV.tr.md`](IPTV.tr.md).

### Referans port neden yama gerektirdi, bu cihaz neden gerektirmiyor

`EmreYavuzalp/openwrt-tplink-ex20v` aynı işi EN7528 üzerinde yapıyor; o çipte
**dahili GSW var, harici switch yok**. Bunu bağlayacak bir DSA sürücüsü
olmadığından `econet-eth`'i yamalıyor
(`158-ex20v-internal-switch-vlan.patch`) ve switch VLAN tablosunu MMIO üzerinden
programlıyor; port ve VLAN'ı çalışma anında seçmek için de bir `debugfs` düğmesi
açıyor.

EX530v'de **DSA ile sürülen bir MT7530** var ve mainline `mt7530` sürücüsü
`mt7530_port_vlan_filtering()`'i zaten uyguluyor. Yani aynı donanım sonucu —
IPTV VLAN'ı yalnızca switch'te, **CPU portu üyesi olmadan** — doğrudan
`/etc/config/network`'ten çıkıyor. Kernel yaması yok, debugfs yok, kernel
sürümü yükseldikçe taşınacak bir şey yok.

### Eklenenler

| Dosya | Ne yapıyor |
|---|---|
| `files/usr/sbin/iptv-apply` | `tivibu` (VLAN 55) / `tvplus` (VLAN 103) / `off` / `status`; `br-lan` device'ını ve `bridge-vlan` bölümlerini yeniden yazıyor |
| `files/etc/config/iptv` | seçilen profili ve portu hatırlıyor; varsayılan `none` |
| `files/etc/uci-defaults/98-iptv-reapply` | config sıfırlandıktan sonra kayıtlı profili yeniden uyguluyor; hiç profil seçilmemişse hiçbir şey yapmıyor |
| `ip-bridge` paketi | `bridge` aracı; VLAN üyeliğini görmek ve doğrulamak için gerekli |

`ip-bridge` önemli: `bridge -c vlan show` olmadan switch'in gerçekte ne
programladığını kanıtlamanın yolu yok, burada sayılan tek kontrol de o.

### Yazdığı config

```
VID 1    lan1, lan2              etiketisiz, pvid   normal LAN
VID 100  wan                     etiketisiz, pvid   internet (br-lan.100)
VID 103  wan (etiketli)
         lan3 (etiketisiz, pvid)                    set-top box'a IPTV
         -- br-lan host üyeliği yok --
```

Arayüzler VLAN device'larına taşınıyor (`network.lan.device='br-lan.1'`,
`network.wan.device='br-lan.100'`) ve `wan6` da `wan`'ı takip ediyor; yoksa artık
var olmayan bir netdev'i göstermeye devam ediyor. `iptv-apply` bu ayrıntıyı
hallediyor; elle yazılan config'lerde genelde atlanıyor.

### Ödünler ve dürüst uyarı

- **Bir LAN soketi gidiyor.** Seçilen port (varsayılan `lan3`) artık normal LAN
  portu değil.
- **`wan` köprüye giriyor.** WAN arayüzü bundan sonra `wan` değil `br-lan.100`
  olarak ifade ediliyor. USB tethering etkilenmiyor — `usbwan` ayrı bir arayüz.
- **Offload etkileşimi yok.** IPTV akışı CPU'ya hiç ulaşmıyor, dolayısıyla
  PPE/WED ayarları onun için geçerli değil.
- **Gerçek bir set-top box ile doğrulanmadı.** VLAN modeli standart DSA ve sürücü
  destekliyor, ama tam VLAN ID'leri, ISS'nin etiketleyip etiketlemediği ve
  `wan`'ın `u*` mi `t` mi istediği hatta bağlı. Gelen sayılar başlangıç noktası,
  garanti değil.
- ONT'niz IPTV'yi zaten kendi portunda etiketisiz veriyorsa bunların hiçbirine
  gerek yok.

---

## Bilinçli dokunulmayanlar

- `target/linux/airoha/dts/en7523-tplink_ex530v_v1.dts` — upstream, bayt bayt aynı
- `openwrt/airoha-ex530v.diff` — aynen uygulandı, 9 kernel patch'inin hepsi +
  mt76 0302 + mac80211 423
- `target/linux/airoha/en7523/config-6.18` — sadece upstream patch içeriği; bu
  fork **hiçbir** `CONFIG_EXTRA_FIRMWARE` eklemiyor (aşağıya bak)
- Diğer tüm `files/` girdileri

### `CONFIG_EXTRA_FIRMWARE` denemesi hakkında

Daha önce `firmware: unavailable` sorununu çözmek için NPU firmware'ini
`CONFIG_EXTRA_FIRMWARE` ile `vmlinux` içine gömmeyi denedik. Bırakıldı, çünkü
**o yazı yanlış alarmdı**: NPU firmware'i normal `/lib/firmware/airoha/`
yolundan sorunsuz boot ediyor, sadece debugfs status dosyası EN7523'te sürüm
bildiremiyor. `TESTING.tr.md`'yi okumadan bunu geri eklemeyin.
