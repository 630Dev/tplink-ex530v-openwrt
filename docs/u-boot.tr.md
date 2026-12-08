[English](u-boot.md) · **Türkçe**

# EX530v üzerindeki vendor U-Boot

Stok bootloader'ın disassemble edilmesinden (EcoNet U-Boot 2014, `tcboot`, `boot`
partition'ının `0x24400` offset'inden başlayan LZMA bloğu, link adresi `0x81e00000`)
ve cihaz üzerinde yapılan testlerden notlar.

## Environment

```
bootcmd=flash tpimg;bootm 81800200
bootdelay=1
ipaddr=192.168.1.1
serverip=192.168.1.100
loadaddr=0x81800000
```

Autoboot'u durdurmak için açılıştan sonraki bir saniye içinde bir tuşa basın; `ECNT>`
istemine düşer. `tftpboot` ve `bootm` çalışıyor; loader gzip ve LZMA FIT imajlarını
anlıyor.

## `flash tpimg`: hangi slot boot ediliyor

1. Boot flag'i okur (aşağıda). `1` ise image1 (slot B), diğer her değer image0 (slot A).
2. **Ham** flash'tan `0x2cc0000` (slot B) ya da `0x4c0000` (slot A) adresindeki 0x200
   baytlık header'ı `0x81800000`'a okur.
3. Payload'u okur: uzunluk = header'ın `0x78` offset'indeki little-endian u32.
4. Tek bir kontrol yapar: offset `0`'daki little-endian u32 `0x03000003` olmalı, değilse
   `tp image format error`. **MD5 ya da imza kontrolü yok.**
5. `root=` değişkenini ayarlar (image0 için `/dev/mtdblock5`, image1 için
   `/dev/mtdblock8`), MAC adresini `misc` + `0x8f100`'den alır ve `bootargs`'ı
   environment'tan yeniden kurar.
6. `bootm 81800200`, header'ın arkasından gelen FIT'i boot eder (FIT hash'leri
   doğrulanır).

Yani slot B imajı şudur: 0x200 baytlık header (magic `03 00 00 03`, `0x78`'de FIT
boyutu, geri kalanı sıfır) ve arkasından kernel + DTB içeren normal bir FIT.
`en7523.mk` içindeki `ex530v-tp-header` build adımı bunu üretiyor.

U-Boot her zaman `root=/dev/mtdblock8 ro` eklediği için OpenWrt kernel'i
`CONFIG_CMDLINE_FORCE` ile derleniyor. Root dosya sistemi sonra kendiliğinden
bulunuyor: `ubi` partition'ı attach ediliyor ve `rootfs` volume'u `ubiblock0_0` oluyor.

## Autoboot'un kullandığı boot flag

Ham flash'ta **`0x5940000`** adresinde 8 bayt (stok `reserve` partition'ının başı):

- bayt 7 = (bayt 0..6 toplamı) & 0xff, değilse `Boot flag csum incorrect, return image0`
- bayt 4 ve bayt 5 ikisi de sıfırdan farklıysa image1 seçilir

Yeni bir cihazda bu alan silinmiş (`0xff`) durumdadır, yani stok firmware (image0)
boot eder.

Bu bayrağı **gizli** `flash bflag <0|1>` alt komutu yazar (`help flash` listesinde
görünmez). Silinmiş flash'ta `flash bflag 1` şunu bırakır:

```
00 00 ff 01 01 01 00 02
```

OpenWrt'nin sysupgrade handler'ı (`target/linux/airoha/en7523/base-files/lib/upgrade/platform.sh`
içindeki `ex530v_set_bootflag`) başarılı bir flash sonrası `reserve` partition'ına
`00 00 00 01 01 01 00 03` yazar — geçerli bir image1 flag'i zaten yoksa. Bu yüzden
RAM imajından tek bir `sysupgrade -n` kurulum için yeterli.

Kontrol:

```
flash read 5940000 10 85000000
md.b 85000000 10
```

## `bootflag` komutu bir tuzak

`bootflag read` / `bootflag swap` **başka** bir flag kullanır: ham flash
`0x1bfc0000` adresinde tek bir ASCII karakter (`'0'` / `'1'`). `flash tpimg` bunu hiç
okumaz, yani `bootflag swap` hangi slotun boot edileceğini değiştirmez. Yalnızca
`0x1bfc0000`'daki erase bloğunun tamamını okuyup yeniden yazar. OpenWrt layout'u UBI
alanını tam o bloğun öncesinde bitiriyor, bloğu `bootflag` olarak map ediyor ve
dokunmuyor.

## BMT pool

Loader `bmt pool size: 163` diyor. Son 163 blok (`0x1d740000` .. son) vendor bad-block
yönetim havuzu: ilk blokta `RAWB` tablosu, son blokta `BMT` tablosu. OpenWrt bu alanı
map etmiyor. Buraya hiçbir şey yazılmamalı.
