[English](ZAPRET.md) · **Türkçe**

# EX530v'de Zapret (DPI atlatma)

[Zapret](https://github.com/bol-van/zapret) bir VPN değil. IP'nizi değiştirmiyor,
trafiği saklamıyor — paketleri öyle yeniden yazıyor ki derin paket denetimi
(DPI) kendi kurallarıyla eşleştiremiyor. Tünel yok, dolayısıyla ek gecikme ve
uzak sunucu da yok.

Bu sayfa EX530v'de çalıştırmayı anlatıyor. Genel bir sansür aşma rehberi değil,
kişisel kullanım için yazıldı.

## İmajda ne var

Zapret'in kendisi OpenWrt paket ağacında **yok**; önceden derlenmiş `.apk`
olarak [remittor/zapret-openwrt](https://github.com/remittor/zapret-openwrt)
tarafından dağıtılıyor. Ama ihtiyaç duyduğu her şey imajda olmak zorunda,
özellikle kernel tarafı sonradan eklenemez.

v0.2.2'den itibaren imajda tüm bağımlılıkları var:

| Paket | Neden |
|---|---|
| `kmod-nft-queue` (+ `kmod-nfnetlink-queue`) | NFQUEUE, nfqws paketleri böyle alıyor. **Kernel modülü — imajda olmak zorunda.** |
| `libnetfilter-queue1` | NFQUEUE'nun kullanıcı tarafı |
| `coreutils`, `coreutils-sleep`, `coreutils-sort` | zapret scriptleri bunları kullanıyor |
| `gzip`, `curl` | config indirme/güncelleme |
| `nftables`, `kmod-nft-nat`, `kmod-nft-offload`, `libcap`, `zlib` | zaten vardı |

Bunlardan biri eksikse paket yöneticisi zapret'i kurmayı reddeder; başka bir
sorun aramadan önce bu listeyi kontrol edin.

## Kurulum

EX530v `arm_cortex-a7`. [Releases sayfasından](https://github.com/remittor/zapret-openwrt/releases)
eşleşen arşivi indirin — `zapret_v<version>_arm_cortex-a7.zip` — ve `apk/`
klasöründen iki dosyayı alın:

```
zapret-<version>-r1.apk
luci-app-zapret-<version>-r1.apk
```

Sonra cihazda:

```sh
# önce çekirdek paket
apk add --allow-untrusted /tmp/zapret-<version>-r1.apk

# sonra LuCI sayfası
apk add --allow-untrusted /tmp/luci-app-zapret-<version>-r1.apk

# LuCI'yi yenile, Services → Zapret görünsün
/etc/init.d/rpcd restart
```

`--allow-untrusted` şart çünkü paket bu cihazın güvendiği bir anahtarla
imzalanmamış. Bu fork'un LuCI'si yüklemelerde o bayrağı zaten geçiyor, yani web
üzerinden yükleme de çalışır.

## Yapılandırma

LuCI'de `Services → Zapret`. Önemli olan **strateji** — yani `nfqws`'ye verilen
argüman dizisi. Evrensel bir değer yok; ISS'nizin DPI'ına bağlı.

Bulmak için:

```sh
cd /opt/zapret
./blockcheck.sh
```

Verdiğiniz alan adına karşı birçok strateji dener ve çalışanı yazar. Birkaç
dakika sürer. Kazanan argümanları LuCI sayfasına yapıştırın ve **Restart**'a
basın — ayarlar o ana kadar uygulanmaz.

Tipik biçim:

```
--filter-udp=443 --dpi-desync=fake --dpi-desync-repeats=6 <HOSTLIST> --new
--filter-tcp=80,443 --dpi-desync=fake,split2 --dpi-desync-ttl=4 <HOSTLIST>
```

`nfqws` genel seçim. `tpws` daha hafif bir alternatif, şeffaf proxy olarak
çalışıyor; NFQUEUE yerine `kmod-nft-tproxy` istiyor ve nfqws hattınızda
aksarsa denenmeye değer.

## Gerçekten çalışıyor mu

```sh
# servis durumu
/etc/init.d/zapret status

# nfqws yaşıyor mu
pgrep -af nfqws

# NFQUEUE kuralları var mı
nft list ruleset | grep -A5 queue

# gezinirken sayaçlar artıyor mu
nft list ruleset | grep -E 'packets|bytes'
```

`pgrep` boşsa sebebi `logread | grep -i zapret` söyler — genelde strateji
sözdizimi hatası ya da eksik queue numarası.

## Uyarılar

- **Zapret IP seviyesindeki engelleri aşamaz**, yalnızca yol üzerindeki DPI'ı.
  Adresle engellenen siteler engelli kalır.
- **Stratejiler eskir.** ISS'ler DPI'ı değiştirir; bugün çalışan gelecek ay
  durur. `blockcheck.sh`'yi tekrar çalıştırmak normal bakım adımı.
- **QUIC/UDP 443** çoğu zaman kendi stratejisini ister (`--filter-udp=443`).
- **Donanımsal offload etkileşimi.** `flow_offloading_hw` açıkken bir bağlantı
  offload edildikten sonra ilk paketler netfilter'ı atlayabilir, dolayısıyla
  desync uygulanmayı bırakır. Zapret çalışıp oturum ortasında duruyorsa
  donanımsal offload'u kapatın:
  ```sh
  uci set firewall.@defaults[0].flow_offloading_hw='0'
  uci commit firewall && /etc/init.d/firewall restart
  ```
  Bunun throughput maliyeti var. Bu SoC'de yazılımsal offload
  (`flow_offloading='1'`, hardware `0`) olağan uzlaşma.
- **Bu bir sansür aşma rehberi olarak yazılmadı.** Üçüncü taraf bir paketi
  çalıştırıyor; upstream desteği bol-van/zapret ve remittor/zapret-openwrt'ta.
