[English](BUILD.md) · **Türkçe**

# Build rehberi

Hedef: TP-Link EX530v v1, Airoha EN7523, kernel 6.18.55.
Kullandığımız ve doğruladığımız ortam: **WSL2 üzerinde Ubuntu 24.04 LTS**,
12 çekirdek, 24 GB RAM.

Başlamadan önce sondaki üç tuzağa bakın. Üçü de gerçek sebepten bambaşka bir yere
işaret eden hatalar üretiyor.

---

## 1. Host dependency'leri

```bash
sudo apt update
sudo apt install -y \
  build-essential clang llvm flex bison g++ gawk gettext git \
  libncurses5-dev libssl-dev python3-setuptools python3-pyelftools \
  rsync swig unzip zlib1g-dev file wget ccache \
  libelf-dev bc cpio time xsltproc subversion \
  autoconf automake libtool pkg-config \
  libgmp3-dev libmpc-dev libmpfr-dev texinfo
```

`fakeroot` zaten kurulu geliyor. Neden gömülü kopyayı ezmemiz gerektiği için
tuzak #3'e bakın.

---

## 2. Kaynak

```bash
git clone --branch airoha https://sirherobrine23.com.br/airoha/openwrt
cd openwrt
git checkout eca3d0b3356211ef708a750c8514352d37424340
# kontrol: kernel 6.18.55
grep LINUX_VERSION-6.18 target/linux/generic/kernel-6.18
```

Bu **tam bir clone** olmalı, worktree değil. Sebebi tuzak #2.

---

## 3. Portu uygula

```bash
# upstream port
cp  <fork>/target/linux/airoha/dts/en7523-tplink_ex530v_v1.dts \
    target/linux/airoha/dts/
git apply <fork>/openwrt/airoha-ex530v.diff

# bu fork'un değişikliği
git apply <fork>/openwrt/our-additions.diff

# ilk boot varsayılanları + avahi config
cp -a <fork>/files .

# build config
cp <fork>/openwrt/diffconfig .config
```

`./scripts/feeds install -a` (adım 5) **bittikten sonra** paket yamalarını uygulayın:

```bash
# ttyd: libwebsockets 5.1 ile hemen çıkmasın
cp <fork>/openwrt/patches/ttyd-110-run-libuv-loop-directly.patch \
   feeds/packages/utils/ttyd/patches/110-run-libuv-loop-directly.patch
```

Bunu unutmak kolay, belirtisi ise kötü: `Services → Terminal` **"connection
refused"** verir, çünkü ttyd açılır, `Listening on port: 7681` yazar ve bir
milisaniye sonra `exit 0` ile kapanır. Detay: `docs/OUR-CHANGES.tr.md`.

`airoha-ex530v.diff` upstream'e göre şunları içeriyor:

- image recipe (TP-Link slot B header, NAND sysupgrade tar)
- sysupgrade handler (ilk kurulumda UBI format, vendor boot flag)
- zorunlu kernel command line
- `config-6.18` içinde `CONFIG_CMDLINE_FORCE`, `CONFIG_EARLY_PRINTK`
- kernel text offset patch'i
- Wi-Fi offload patch'leri `9991`–`9996`
- mt76 `0302`, mac80211 `423`

Hepsi aynen uygulanıyor.

---

## 4. Build kullanıcısı

OpenWrt root olarak derlenmiyor (tuzak #1). root iken normal bir kullanıcı açıp
oraya geçin:

```bash
useradd -m -s /bin/bash builder
mv /root/openwrt /home/builder/openwrt
chown -R builder:builder /home/builder/openwrt
su - builder
cd ~/openwrt
```

---

## 5. Feed'ler ve config

```bash
./scripts/feeds update -a
./scripts/feeds install -a
make defconfig
```

Beklenen ve görmezden gelinecek gürültü:

```
WARNING: Makefile 'package/feeds/video/...' has a dependency on 'libffi', which does not exist
tmp/.config-package.in: error: recursive dependency detected! ... qt5base / qt6base
```

Bunlar ilgisiz `video` feed'inden geliyor, bu hedefi etkilemiyor. `defconfig`
yine de `.config`'i başarıyla yazıyor.

Kritik olanların çözüldüğünü kontrol edin:

```bash
grep -E '^CONFIG_PACKAGE_(bridger|iperf3|avahi-dbus-daemon|umdns|tc-full|ip-full)=y$' .config
grep    '^CONFIG_TARGET_airoha_en7523_DEVICE_tplink_ex530v-v1=y$' .config
```

Biri eksikse `feeds install -a` yarım kalmıştır, tekrar çalıştırın.

---

## 6. Build

```bash
make -j$(nproc) FAKEROOT=/usr/bin/fakeroot-sysv
```

`FAKEROOT=/usr/bin/fakeroot-sysv` **zorunlu**. Sebebi tuzak #3.

12 çekirdekte kabaca:

| Aşama | Süre |
|---|---|
| tools (LLVM-BPF kaynaktan dahil) | ~45–60 dk |
| toolchain | ~20–30 dk |
| paketler | ~15–25 dk |
| image'lar | ~2 dk |

Elinizde önceki bir build'den `llvm-bpf` dizini varsa, build'den önce ağaç köküne
`llvm-bpf` adıyla kopyalayın. `defconfig` sonrasında
`CONFIG_USE_LLVM_PREBUILT=y` seçiliyor ve uzun LLVM derlemesi atlanıyor.

---

## 7. Çıktı

```
bin/targets/airoha/en7523/
  openwrt-airoha-en7523-tplink_ex530v-v1-initramfs-kernel.bin
  openwrt-airoha-en7523-tplink_ex530v-v1-squashfs-sysupgrade.bin
  openwrt-airoha-en7523-tplink_ex530v-v1-squashfs-slotb-kernel.bin
  openwrt-airoha-en7523-tplink_ex530v-v1-squashfs-rootfs.squashfs
  openwrt-airoha-en7523-tplink_ex530v-v1.manifest
  sha256sums
```

---

## 8. Flash etmeden önce doğrula

Rootfs'i çıkarıp daha önce başımıza iş açan şeylere bakın:

```bash
unsquashfs -d /tmp/sq bin/targets/airoha/en7523/*-rootfs.squashfs 2>/dev/null || \
  staging_dir/host/bin/unsquashfs4 -d /tmp/sq \
  build_dir/target-arm_cortex-a7_musl_eabi/linux-airoha_en7523/root.squashfs

# bridger düzeltmesi gerçekten girmiş mi
strings /tmp/sq/usr/sbin/bridger | grep -c nl_geterror      # >= 1 bekleniyor

# avahi hazır ve açık mı
grep -E 'enable-reflector|reflect-ipv4' /tmp/sq/etc/avahi/avahi-daemon.conf
ls /tmp/sq/etc/rc.d/ | grep avahi

# tc var mı
ls -l /tmp/sq/sbin/tc
```

Manifest'in uyuşması yetmiyor. Daha önce bir image'ı eski bridger pin'iyle
yayınladık, manifest ise çoktan yeni sürümü gösteriyordu — paket bayat bir
`build_dir`'den yeniden derlenmişti. Binary'ye bakın.

---

# Üç tuzak

## Tuzak 1 — root olarak build

```
configure: error: you should not run configure as root
(set FORCE_UNSAFE_CONFIGURE=1 in environment to bypass this check)
    ERROR: tools/tar failed to build.
```

OpenWrt'nin `tools/tar`'ı root olarak `configure` çalıştırmayı reddediyor.
`FORCE_UNSAFE_CONFIGURE` **vermeyin**; normal kullanıcı olarak derleyin (adım 4).
Root build'ler ayrıca `build_dir` içinde root sahipli dosyalar bırakıyor ve
sonraki build'lerde kullanıcıyı bozuyor.

## Tuzak 2 — git worktree

```
ERROR: info field 'version' has invalid value: package version is invalid
```

`base-files` paket sürümünü `git describe`'dan alıyor. Bir **worktree**'de `.git`
işaretçi dosyası olduğu için sürüm `261203.22782~unknown` değerine düşüyor ve
`apk mkpkg` bunu reddediyor. Belirti, packaging sırasında `base-files` veya
`libc` hatası — git sorununa hiç benzemiyor.

Tam `git clone` kullanın. Kontrol:

```bash
git describe --always --tags      # 'unknown' değil, tag benzeri bir şey dönmeli
```

## Tuzak 3 — paralel build'de gömülü fakeroot

```
libfakeroot: connect: Connection refused
make[2]: *** [...libc-1.2.6-r5.apk] Error 1
```

OpenWrt kendi `fakeroot`'unu (**2.1.3**) `staging_dir/host/bin/fakeroot` altında
derliyor ve her `apk mkpkg`'de onu kullanıyor. Bu ortamda eşzamanlılığa dayanıklı
değil:

| Test | Sonuç |
|---|---|
| aynı anda 1 çağrı | çalışıyor |
| 4 paralel | patlıyor |
| 8 paralel | patlıyor |
| sistem `fakeroot` 1.33, 8 paralel | çalışıyor |

`-j12` ile eşzamanlı her paket packaging'de patlıyor, bu da `libs/toolchain`,
`gpio-button-hotplug` ve `opennpu` aynı anda bozulmuş gibi görünüyor.

`rules.mk` içinde `FAKEROOT := $(STAGING_DIR_HOST)/bin/fakeroot` var ve make
komut satırından verilen değer bunu eziyor:

```bash
make -j$(nproc) FAKEROOT=/usr/bin/fakeroot-sysv
```

Uzun build'e başlamadan önce ezip ezmediğini test edin:

```bash
make package/libs/toolchain/compile FAKEROOT=/usr/bin/fakeroot-sysv -j4
ls -l bin/targets/airoha/en7523/packages/libc-*.apk   # oluşmuş olmalı
```
