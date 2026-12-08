**English** · [Türkçe](TESTING.tr.md)

# Measurements on real hardware

EX530v v1, kernel 6.18.55. All runs use `iperf3`, 5 parallel streams (`-P 5`),
30-second tests.

---

## Wired

| Test | Result |
|---|---|
| Wired ↔ wired (bridge) | **~900 Mbps** |

This is the datapath reference. Whatever the Wi-Fi numbers are, the wired link is
gigabit and clean.

---

## Wi-Fi upload (client → AP)

Path: `iPhone → Wi-Fi → NPU → PPE → AP`

| Device | Result | Retransmits |
|---|---|---|
| iPhone 13 | **508 Mbps** | **0** |
| iPhone 15 | 478 Mbps | 1015 |

508 Mbps with zero retransmits means the link was clean. The 1015-retransmit run
was the iPhone 15 — same spot, same band. So that difference came from the
device, not the AP.

The port README's Wi-Fi upload expectation is **~58 MB/s (464 Mbps)** and CPU
**~6 %**. We measured **59.8 MB/s, CPU 5–7 %** — just above spec.

---

## Wi-Fi download (AP → client)

The port README's Wi-Fi download expectation, over the **PPE → WDMA → WED** path,
is **~92–106 MB/s (736–848 Mbps)** at CPU 6–12 %.

That path only engages when the device is in **router mode**.

| Mode | Result |
|---|---|
| **Router mode** (NAT + DHCP, own subnet) | **~850 Mbps** |
| Dumb AP, bridge mode | ~500 Mbps |

The ~850 Mbps in router mode is at the very top of the spec range (736–848) and
above the ~750 Mbps the main router delivers with the same phone. Both devices
are EX530v, so the difference is not hardware, it is the **mode**.

---

## Why bridge mode stays at ~500

Worth stating plainly: this is not a fault, it is by design.

The condition in bridger's `flow.c`:

```c
if (!fdb_in->dev->br && !fdb_out->dev->br)
        bridger_nl_flow_offload_add(flow);
else
        bridger_nl_flow_offload_del(flow);
```

In a dumb AP every endpoint is a bridge member, so the code always takes the
`else` branch. bridger **deliberately** produces no tc-flower rule for bridged
traffic — that path is for *routed* traffic only. Instead it uses a software eBPF
redirect:

```
lan1      ingress_bpf=1  egress_bpf=0
lan2      ingress_bpf=1  egress_bpf=0
lan3      ingress_bpf=1  egress_bpf=0
wan       ingress_bpf=1  egress_bpf=0
phy0-ap0  ingress_bpf=1  egress_bpf=0
phy1-ap0  ingress_bpf=1  egress_bpf=0
```

`bridger_input:[15] direct-action jited`, `cls_bpf` refcount 7. It works, but in
software. On this SoC a software bridge tops out around 500 Mbps.

There is no way to use the WED hardware path for bridged traffic without writing
a short patch — and that patch is a maintenance burden.

---

## The NPU false alarm

`/sys/kernel/debug/airoha_npu/status` says:

```
firmware: unavailable
```

That does **not** mean the NPU is not running. The EN7523 firmware does not
implement `GET_NPU_VERSION`:

```c
.wlan_func_get = {
        ...
        [WLAN_FUNC_GET_WAIT_NPU_VERSION] = WLAN_FUNC_GET_WAIT_MAX,  /* absent */
}
```

The status file prints that string when `fw_version_valid` is false, and on this
SoC it is always false. So the file is saying "version unknown", not "no
firmware".

The authoritative source is the NPU's own UART output (it interleaves with the
console):

```
[  NPU CORE 0] NPU Version: OpenNPU v8.0.0_KITE_7d2e33b77951...
[  NPU CORE 0] core 0: RV32ACFIMUX ... self-test ok (1b972363, 110575 cycles)
[  NPU CORE 1] core 1: ... self-test ok
[  NPU CORE 2] core 2: ... self-test ok
[  NPU CORE 3] core 3: ... self-test ok
[  NPU CORE 0] [OpenNPU] hwnat_requested=1
[  NPU CORE 0] Support NPU Wifi Offload
[  NPU CORE 0] runner band=0 enable=1 mask=1
[  NPU CORE 0] runner band=1 enable=1 mask=3
```

Firmware loaded, all four cores booted, self-tests passed, hardware NAT
requested, both radio bands registered. The NPU is running.

Two cores sitting at 5–7 % while pushing 518 Mbps confirms it too — if software
were forwarding, one core would be at 100 %.

### The `CONFIG_EXTRA_FIRMWARE` experiment

At one point we embedded the NPU firmware into `vmlinux` to "fix" that string
(`CONFIG_EXTRA_FIRMWARE` + `target/linux/airoha/files/firmware/airoha/`). We
verified both binaries were exactly inside vmlinux. Nothing changed, because
nothing was wrong. That is why it is **not** in this fork.

---

## Warnings you can ignore

These are normal; do not chase them:

```
airoha_wed1: error status=00080000
```

`MTK_WED_EXT_INT_STATUS_RX_DRV_INIT_WDMA_EN` (bit 19). It fires once while
mt7915 attaches, before any flow exists. An init event.

```
EN7523 PPE0 SRAM size mismatch: wrote 7, read 6, TB_CFG=e670fffc
Configuring PPE 0: SRAM entries 7, DRAM entries 4, stats entries -95
```

These lines are printed in the **`NPU not attached`** state, i.e. on the fallback
path outside the NPU. A negative `stats entries` is obviously a nonsense read.
Cosmetic; it does not affect measured throughput.

```
eeprom load fail, use default bin
Invalid MAC address, using random address ...
```

Printed when calibration cannot be read from the `misc` partition. On this device
MAC and calibration read correctly; if you see it, check access to `misc`.

---

## What caps the Wi-Fi speed

Under the conditions we measured:

```
channel 36 (5180 MHz), width: 80/160 MHz
signal: -75 dBm
tx bitrate: 720.6 Mbit/s  HE-MCS 7, NSS 2
expected throughput: 609 Mbps
delivered: 519 Mbps  (72 % of PHY)
```

On TCP over Wi-Fi, 70–75 % of PHY is normal: 802.11 framing and ACKs take ~15 %,
TCP overhead ~30 %.

- **iPhones are 2×2 80 MHz on 5 GHz.** Even if the AP offers 160 MHz, the client
  stays at 80. So trying a 160 MHz channel changes nothing with iPhones.
- `-75 dBm` is normal for this AP (2×2, internal antennas). A better signal
  brings a higher MCS.
- Under `TR/ETSI` regulation, 5150–5250 is only 80 MHz wide. The only block that
  really supports 160 MHz is `5470–5725`. `channel 36` + `HE160` lands on a
  half-DFS channel and clients fall back to 80 anyway — `HE80` is cleaner.
