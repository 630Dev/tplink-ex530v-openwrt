**English** · [Türkçe](BUILD.tr.md)

# Build guide

Target: TP-Link EX530v v1, Airoha EN7523, kernel 6.18.55.
Environment we used and verified: **Ubuntu 24.04 LTS on WSL2**, 12 cores,
24 GB RAM.

Read the three traps at the end before you start. All three produce errors that
point somewhere other than the actual cause.

---

## 1. Host dependencies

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

`fakeroot` is already installed. See trap #3 for why the bundled copy has to be
overridden.

---

## 2. Source

```bash
git clone --branch airoha https://sirherobrine23.com.br/airoha/openwrt
cd openwrt
git checkout eca3d0b3356211ef708a750c8514352d37424340
# check: kernel 6.18.55
grep LINUX_VERSION-6.18 target/linux/generic/kernel-6.18
```

This must be a **full clone**, not a worktree. Reason: trap #2.

---

## 3. Apply the port

```bash
# upstream port
cp  <fork>/target/linux/airoha/dts/en7523-tplink_ex530v_v1.dts \
    target/linux/airoha/dts/
git apply <fork>/openwrt/airoha-ex530v.diff

# this fork's change
git apply <fork>/openwrt/our-additions.diff

# first-boot defaults + avahi config
cp -a <fork>/files .

# build config
cp <fork>/openwrt/diffconfig .config
```

**After** `./scripts/feeds install -a` (step 5), apply the package patches:

```bash
# ttyd: do not exit immediately with libwebsockets 5.1
cp <fork>/openwrt/patches/ttyd-110-run-libuv-loop-directly.patch \
   feeds/packages/utils/ttyd/patches/110-run-libuv-loop-directly.patch
```

This one is easy to forget and its symptom is bad: `Services → Terminal` shows
**"connection refused"** because ttyd starts, prints `Listening on port: 7681`
and exits 0 a millisecond later. Details in `docs/OUR-CHANGES.md`.

`airoha-ex530v.diff` contains, relative to upstream:

- image recipe (TP-Link slot B header, NAND sysupgrade tar)
- sysupgrade handler (UBI format on first install, vendor boot flag)
- forced kernel command line
- `CONFIG_CMDLINE_FORCE`, `CONFIG_EARLY_PRINTK` in `config-6.18`
- kernel text offset patch
- Wi-Fi offload patches `9991`–`9996`
- mt76 `0302`, mac80211 `423`

All of it is applied verbatim.

---

## 4. Build user

OpenWrt does not build as root (trap #1). If you are root, create a normal user
and switch to it:

```bash
useradd -m -s /bin/bash builder
mv /root/openwrt /home/builder/openwrt
chown -R builder:builder /home/builder/openwrt
su - builder
cd ~/openwrt
```

---

## 5. Feeds and config

```bash
./scripts/feeds update -a
./scripts/feeds install -a
make defconfig
```

Expected noise, safe to ignore:

```
WARNING: Makefile 'package/feeds/video/...' has a dependency on 'libffi', which does not exist
tmp/.config-package.in: error: recursive dependency detected! ... qt5base / qt6base
```

These come from the unrelated `video` feed and do not affect this target.
`defconfig` still writes `.config` successfully.

Check that the critical selections resolved:

```bash
grep -E '^CONFIG_PACKAGE_(bridger|iperf3|avahi-dbus-daemon|umdns|tc-full|ip-full)=y$' .config
grep    '^CONFIG_TARGET_airoha_en7523_DEVICE_tplink_ex530v-v1=y$' .config
```

If one is missing, `feeds install -a` did not finish; run it again.

---

## 6. Build

```bash
make -j$(nproc) FAKEROOT=/usr/bin/fakeroot-sysv
```

`FAKEROOT=/usr/bin/fakeroot-sysv` is **mandatory**. Reason: trap #3.

On 12 cores, roughly:

| Stage | Time |
|---|---|
| tools (including LLVM-BPF from source) | ~45–60 min |
| toolchain | ~20–30 min |
| packages | ~15–25 min |
| images | ~2 min |

If you already have an `llvm-bpf` directory from a previous build, copy it to the
tree root as `llvm-bpf` before building. After `defconfig`,
`CONFIG_USE_LLVM_PREBUILT=y` is selected and the long LLVM compile is skipped.

---

## 7. Output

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

## 8. Verify before flashing

Extract the rootfs and check the things that have bitten us before:

```bash
unsquashfs -d /tmp/sq bin/targets/airoha/en7523/*-rootfs.squashfs 2>/dev/null || \
  staging_dir/host/bin/unsquashfs4 -d /tmp/sq \
  build_dir/target-arm_cortex-a7_musl_eabi/linux-airoha_en7523/root.squashfs

# did the bridger fix actually land
strings /tmp/sq/usr/sbin/bridger | grep -c nl_geterror      # expect >= 1

# is avahi present and enabled
grep -E 'enable-reflector|reflect-ipv4' /tmp/sq/etc/avahi/avahi-daemon.conf
ls /tmp/sq/etc/rc.d/ | grep avahi

# is tc there
ls -l /tmp/sq/sbin/tc
```

The manifest matching is not enough. We once shipped an image with the old
bridger pin while the manifest already showed the new version — the package had
been rebuilt from a stale `build_dir`. Look at the binary.

---

# The three traps

## Trap 1 — building as root

```
configure: error: you should not run configure as root
(set FORCE_UNSAFE_CONFIGURE=1 in environment to bypass this check)
    ERROR: tools/tar failed to build.
```

OpenWrt's `tools/tar` refuses to run `configure` as root. Do **not** set
`FORCE_UNSAFE_CONFIGURE`; build as a normal user (step 4). Root builds also leave
root-owned files in `build_dir` and break subsequent builds for the user.

## Trap 2 — git worktree

```
ERROR: info field 'version' has invalid value: package version is invalid
```

`base-files` derives its package version from `git describe`. In a **worktree**
`.git` is a pointer file, so the version collapses to something like
`261203.22782~unknown` and `apk mkpkg` rejects it. The symptom is a `base-files`
or `libc` failure during packaging — nothing like a git problem.

Use a full `git clone`. Check:

```bash
git describe --always --tags      # must not be 'unknown', should look like a tag
```

## Trap 3 — bundled fakeroot under parallel build

```
libfakeroot: connect: Connection refused
make[2]: *** [...libc-1.2.6-r5.apk] Error 1
```

OpenWrt builds its own `fakeroot` (**2.1.3**) at
`staging_dir/host/bin/fakeroot` and uses it for every `apk mkpkg`. It is not
concurrency-safe in this environment:

| Test | Result |
|---|---|
| 1 call at a time | works |
| 4 in parallel | fails |
| 8 in parallel | fails |
| system `fakeroot` 1.33, 8 in parallel | works |

With `-j12` every concurrent package dies during packaging, which makes it look
like `libs/toolchain`, `gpio-button-hotplug` and `opennpu` all broke at once.

`rules.mk` has `FAKEROOT := $(STAGING_DIR_HOST)/bin/fakeroot`, and a value passed
on the make command line overrides it:

```bash
make -j$(nproc) FAKEROOT=/usr/bin/fakeroot-sysv
```

Test that the override works before starting a long build:

```bash
make package/libs/toolchain/compile FAKEROOT=/usr/bin/fakeroot-sysv -j4
ls -l bin/targets/airoha/en7523/packages/libc-*.apk   # must exist
```
