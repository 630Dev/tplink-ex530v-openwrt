[English](IPTV.md) · **Türkçe**

# Operatör IPTV'si (Tivibu / TV+) — EX530v

Türk Telekom ve Turkcell Superonline, IPTV'yi internetle **aynı fiber üzerinde
ikinci bir VLAN** olarak gönderiyor. Set-top box bunu normal bir LAN
soketinden **etiketisiz** bekliyor. Router'ın bu trafiği yönlendirmesi
gerekmiyor — bu bir katman-2 geçiş, ve en temiz yeri switch.

Bu doküman EX530v'de bunun nasıl çalıştığını ve çalışan bir uci tarifini
anlatıyor. **Bir şeyi değiştirmeden önce "Uyarılar" bölümünü okuyun.**

## Referans portlar bunu nasıl yapıyor

`EmreYavuzalp/openwrt-tplink-ex20v`, EN7528 (SoC içi GSW, harici switch yok)
için bunu **kernel yamasıyla** çözüyor: `158-ex20v-internal-switch-vlan.patch`,
switch VLAN tablosunu doğrudan MMIO üzerinden programlıyor, ardından bir
`debugfs` düğmesi açıyor:

```
echo "3 103" > /sys/kernel/debug/econet_ex20v/iptv   # LAN3, VLAN 103
echo 0      > /sys/kernel/debug/econet_ex20v/iptv   # kapat
```

`ex20v_iptv` uci config'i ve init script'i bu seçimi kalıcı tutup her boot'ta
yeniden uyguluyor. Saf donanım köprüsü: IPTV VLAN'ine bilerek **CPU portu üyesi
verilmiyor**, böylece Linux tek bir IPTV paketi bile görmüyor.

## EX530v neden daha kolay

EX530v'de **DSA ile sürülen MT7530** var ve mainline `mt7530` sürücüsü
`mt7530_port_vlan_filtering()` uyguluyor. Yani aynı sonuç — CPU'ya hiç uğramayan
donanım VLAN köprüsü — tamamen `/etc/config/network` üzerinden üretilebiliyor:
**kernel yaması yok, özel debugfs düğmesi yok.**

Eksik tek parça `bridge` kullanıcı aracıydı; o `ip-bridge` paketiyle geliyor ve
imajda yoktu. v0.2.1'den itibaren dahil.

## VLAN numaraları

Bunlar bizden değil, operatörden geliyor. Güvenmeden önce kendinizinkini
doğrulayın.

| Servis | İnternet VLAN | IPTV VLAN |
|---|---|---|
| Türk Telekom (Tivibu) | 35 (PPPoE kullanılıyorsa) | **55** |
| Turkcell Superonline (TV+) | 2 | **103** |

ONT/modem internet tarafını zaten yapıyorsa, WAN'ınız etiketisiz DHCP olabilir
ve yalnızca IPTV VLAN'i etiketli gelir.

## Kolay yol: `iptv-apply`

İmajda config'i sizin yerinize yazan küçük bir yardımcı var:

```sh
iptv-apply tivibu lan3     # Türk Telekom Tivibu, VLAN 55, lan3 üzerinde
iptv-apply tvplus lan3     # Turkcell Superonline TV+, VLAN 103, lan3 üzerinde
iptv-apply off             # üç LAN portu da normale döner
iptv-apply status          # yapılandırma ve switch'in gerçek durumu
```

`/etc/config/network` dosyasını yeniden yazıyor, seçimi `/etc/config/iptv`
içinde saklıyor ve ağı yeniden başlatıyor. Port vermezseniz varsayılan IPTV
soketi `lan3`.

Bu sayfanın geri kalanı neyi değiştirdiğini, nasıl doğrulanacağını ve nerede
ters gidebileceğini anlatıyor — güvenmeden önce bir kez okumaya değer.

## Tarif (`iptv-apply` ne yazıyor)

Switch açısından hedef:

```
VID 1    lan1, lan2            etiketisiz        normal LAN
VID 100  wan                   CPU'ya etiketli   internet (WAN arayüzü)
VID 103  wan (etiketli)
         lan3 (etiketisiz, pvid)                  set-top box'a IPTV
         -- CPU üyesi yok --
```

`lan3` feda ediliyor: normal LAN portu olmaktan çıkıp IPTV soketi oluyor. EX20v
de aynı takası yapıyor.

`/etc/config/network` (router mode, Superonline örneği — Tivibu için numaraları
değiştirin):

```
config device
	option name 'br-lan'
	option type 'bridge'
	list ports 'lan1'
	list ports 'lan2'
	list ports 'lan3'
	list ports 'wan'

config bridge-vlan
	option device 'br-lan'
	option vlan '1'
	list ports 'lan1:u*'
	list ports 'lan2:u*'

config bridge-vlan
	option device 'br-lan'
	option vlan '100'
	list ports 'wan:u*'

config bridge-vlan
	option device 'br-lan'
	option vlan '103'
	list ports 'wan:t'
	list ports 'lan3:u*'

config interface 'lan'
	option device 'br-lan.1'
	option proto 'static'
	option ipaddr '192.168.2.1'
	option netmask '255.255.255.0'

config interface 'wan'
	option device 'br-lan.100'
	option proto 'dhcp'
```

Sözdizimi notları:

- `u*` = etiketisiz, `*` o portu o VLAN'in PVID'i yapar.
- `t` = etiketli.
- `lan3` **yalnızca** VLAN 103'te geçiyor. VLAN 1'e de eklerseniz set-top box
  ile LAN'ınız aynı broadcast alanına düşer.
- VLAN 103'te `br-lan` (host) üyeliği yok; IPTV akışını CPU'dan uzak tutan şey
  tam olarak bu.

Sonra:

```sh
/etc/init.d/network restart
```

## Doğrulama

```sh
# switch'in gerçekten sahip olduğu VLAN tablosu
bridge -c vlan show

# lan3 yalnızca IPTV VLAN'inde mi
bridge vlan show dev lan3

# set-top box yayın yaparken CPU yükü: düz kalmalı
top -bn1 | head -12

# IPTV trafiği br-lan'de GÖRÜNMEMELİ
tcpdump -i br-lan -c 20 -nn 'vlan 103'
```

IPTV VLAN'inin CPU üyesi olsaydı o `tcpdump`'ta paket görürdünüz. Hiç
görmemelisiniz — işi switch'te yapmanın anlamı bu.

## Geri alma

`lan3`'ü VLAN 1'e geri koyup 103 bloğunu kaldırın:

```sh
uci delete network.@bridge-vlan[2]
uci set network.@bridge-vlan[0].ports='lan1:u* lan2:u* lan3:u*'
uci commit network
/etc/init.d/network restart
```

Ya da kopyasını sakladığınız bir config üzerine `-n` vermeden `sysupgrade`
yapın.

## Uyarılar

- **Gerçek bir set-top box ile test edilmedi.** VLAN modeli standart DSA ve
  sürücü destekliyor, ama tam VLAN numaraları, operatörün etiketleyip
  etiketlemediği ve `wan`'ın `u*` mü `t` mi olması gerektiği hattınıza bağlı.
  Yukarıdaki numaraları başlangıç noktası sayın.
- **Router mode yeniden düzenlemesi.** `wan`'ı `br-lan` içine almak, WAN
  arayüzünün ifade biçimini değiştiriyor (`wan` yerine `br-lan.100`). USB
  tethering de kullanıyorsanız `usbwan`'a dokunmayın — ayrı bir arayüz, etkilenmez.
- **Bir LAN soketi kaybedilir.** `lan3` IPTV portu olur.
- **IPTV akışı için donanımsal hızlandırma gerekmez** — CPU'ya hiç uğramıyor,
  dolayısıyla PPE/WED ayarları onu etkilemez.
- ONT'niz IPTV'yi zaten ayrı bir porttan etiketisiz veriyorsa bunların hiçbirine
  gerek yok: set-top box'ı o porta takın.
