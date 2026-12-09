[English](ZAPRET.md) · **Türkçe**

# EX530v'de Zapret — DPI Atlatma / Sansür Bypass

[Zapret](https://github.com/bol-van/zapret) bir VPN değil. IP'nizi değiştirmiyor,
trafiği saklamıyor — paketleri öyle yeniden yazıyor ki derin paket denetimi
(DPI) kendi kurallarıyla eşleştiremiyor. Tünel yok, dolayısıyla ek gecikme ve
uzak sunucu da yok.

Amacı **ISS seviyesindeki DPI filtrelemesini ve sansürü atlatmak**: bağlantıyı
sıfırlayan, TLS ClientHello'yu düşüren, DNS yanıtlarını değiştiren ya da belirli
servisleri kısıtlayan müdahaleler. Paketler tünellenmek yerine yeniden
şekillendirildiği için engel aradığı deseni hiç görmez, hedef sunucu ise sıradan
bir bağlantı görür.

Bu sayfa EX530v'de kendi ağınızda kişisel kullanım için çalıştırmayı anlatıyor.

## İmajda ne var

Zapret'in kendisi OpenWrt paket ağacında **yok**; önceden derlenmiş `.apk`
olarak [remittor/zapret-openwrt](https://github.com/remittor/zapret-openwrt)
tarafından dağıtılıyor. Ama ihtiyaç duyduğu her şey imajda olmak zorunda,
özellikle kernel tarafı sonradan eklenemez.

v0.3.0'dan itibaren imajda tüm bağımlılıkları var:

| Paket | Neden |
|---|---|
| `kmod-nft-queue` (+ `kmod-nfnetlink-queue`) | NFQUEUE, nfqws paketleri böyle alıyor. **Kernel modülü — imajda olmak zorunda.** |
| `libnetfilter-queue1` | NFQUEUE'nun kullanıcı tarafı |
| `coreutils`, `coreutils-sleep`, `coreutils-sort` | zapret scriptleri bunları kullanıyor |
| `gzip`, `curl` | config indirme/güncelleme |
| `nftables-json`, `kmod-nft-nat`, `kmod-nft-offload`, `libcap`, `zlib` | zaten vardı |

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
çalışıyor; `kmod-nft-tproxy` istiyor ama o modül bu imajda **yok**, yani burada
NFQUEUE (`nfqws`) yolunu kullanın.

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

## Flow offload: "zapret bozuk" gibi görünen arıza

Bu karttaki tuzak bu ve her şeyden önce okunmalı.

**Belirti:** zapret *router'ın kendisinden* test edince çalışıyor (SSH'tan
`curl`), ama arkasındaki istemciler hâlâ engelleniyor. Ya da sayfanın ilk
isteğinde çalışıp oturum ortasında ölüyor.

**Sebep:** fw4 forward zincirine şunu koyuyor:

```
meta l4proto { tcp, udp } flow offload @ft;
```

ve flowtable'ın kendisi `ingress`'e takılıyor. Bir akış offload edildiğinde
paketleri normal netfilter yolundan tamamen çıkıyor — `nfqws` TLS ClientHello'yu
hiç almıyor, dolayısıyla desync edecek bir şey olmuyor. Router'ın kendi
başlattığı bağlantılar flowtable yoluna girmiyor; yerel testin geçmeye devam
etmesi de sorunu gizliyor.

**Alışılmış tavsiye bu donanımda yanlış.** Offload'u kapatmak zapret'i
çalıştırıyor ama bu SoC'nin bütün amacını çöpe atıyor. Kablolu istemciden dört
paralel akışla burada ölçülen:

| Yapılandırma | Throughput | Bypass çalışıyor |
|---|---|---|
| offload açık (hw), zapret kapalı | ~863 Mbps | — |
| offload tamamen kapalı, zapret açık | ~229 Mbps | evet |
| **kapılı offload (bu fork), zapret açık** | **~700 Mbps** | **evet** |

**Çözüm**, her bağlantının ilk paketlerinin netfilter'dan geçmesine izin verip
gerisini flowtable'a devretmek. Zapret'in yalnızca el sıkışmaya ihtiyacı var;
toplu verinin denetlenmesi gerekmiyor. Offload kuralına tek bir koşul yetiyor:

```
meta l4proto { tcp, udp } ct original packets gt 9 flow offload @ft;
```

Bu fork bunu `/etc/init.d/zapret-flowgate` olarak taşıyor (START=18, yani
`firewall`'ın S19'undan önce çalışıyor). fw4 şablonunu idempotent biçimde
yamalıyor; `firewall4` güncellemesi şablonu değiştirse bile kapıyı geri koyuyor.
Yerinde olduğunu şöyle doğrulayın:

```sh
nft list ruleset | grep 'flow add'
# beklenen: meta l4proto { tcp, udp } ct original packets > 9 flow add @ft
```

9 sayısı zapret'in kendi kuyruk kuralıyla (`ct original packets 1-9`) eşleşiyor.
Neden değiştirdiğinizi bilmiyorsanız ikisine de dokunmayın.

Kapıyla uğraşmak istemiyorsanız ve throughput umurunuzda değilse, eski basit
cevap offload'u tamamen kapatmak:

```sh
uci set firewall.@defaults[0].flow_offloading='0'
uci set firewall.@defaults[0].flow_offloading_hw='0'
uci commit firewall && /etc/init.d/firewall restart
```

## Türk hattında geçtiği bilinen bir strateji

Evrensel bir değer değil, ama iyi bir başlangıç. Bir Türk Telekom fiber hattında
`blockcheck.sh` şunu HTTP, TLS 1.2 ve TLS 1.3'te birden geçirdi:

```
--filter-tcp=80,443 <HOSTLIST> --dpi-desync=fake,split2 --dpi-desync-split-pos=2
  --dpi-desync-fooling=badseq --dpi-desync-badseq-increment=0
  --dpi-desync-autottl=-5 --dpi-desync-cutoff=n4 --dpi-desync-repeats=6
  --new --filter-udp=443 <HOSTLIST_NOAUTO> --dpi-desync=fake
  --dpi-desync-repeats=6
  --dpi-desync-fake-quic=/opt/zapret/files/fake/quic_initial_www_google_com.bin
```

Bu, GoodbyeDPI `-5` presetinin çevirisi: `-f 2 -e 2` → 2. konumda `split2`,
`--reverse-frag` → `fake`+`split2` sıralaması, `--auto-ttl` →
`--dpi-desync-autottl=-5`, `--max-payload` → `--dpi-desync-cutoff`. Ek olan
`--dpi-desync-fooling=badseq`, GoodbyeDPI'nin `--wrong-seq` muadili ve hop
sayısına bağlı olmadığı için ISS TTL davranışını değiştirse de bozulmuyor.

## Uyarılar

- **Zapret IP seviyesindeki engelleri aşamaz**, yalnızca yol üzerindeki DPI'ı.
  Adresle engellenen siteler engelli kalır. Stratejiyi suçlamadan önce ikisini
  ayırın: engelli adres genelde connect aşamasında asılı kalır, aktif DPI ise
  milisaniyeler içinde TCP RST ile cevap verir. `curl -v` hangisi olduğunu
  gösterir.
- **Stratejiler eskir.** ISS'ler DPI'ı değiştirir; bugün çalışan gelecek ay
  durur. `blockcheck.sh`'yi tekrar çalıştırmak normal bakım adımı.
- **QUIC/UDP 443** çoğu zaman kendi stratejisini ister (`--filter-udp=443`),
  yukarıda ayrı bir `--new` bloğu olmasının sebebi bu.
- **Kapsam.** Bu sayfa, DPI tabanlı sansürü aşmak için Zapret'in bu router'da
  nasıl çalıştırılacağını anlatıyor. Üçüncü taraf bir paket; upstream desteği
  bol-van/zapret ve remittor/zapret-openwrt'ta. Bulunduğunuz ülkede bunu
  yasadışı kılan kurallar sizin sorumluluğunuzda, bu repo'nun değil.
