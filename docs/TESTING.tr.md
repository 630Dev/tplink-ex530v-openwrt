[English](TESTING.md) · **Türkçe**

# Gerçek donanımda ölçümler

EX530v v1, kernel 6.18.55. Hepsinde `iperf3`, 5 paralel stream (`-P 5`),
30 saniyelik testler.

---

## Kablolu

| Test | Sonuç |
|---|---|
| Kablolu ↔ kablolu (bridge) | **~900 Mbps** |

Datapath'ın referansı bu. Wi-Fi hızlarından hangisi olursa olsun, kablolu hat
gigabit ve sorunsuz.

---

## Wi-Fi upload (istemci → AP)

Yol: `iPhone → Wi-Fi → NPU → PPE → AP`

| Cihaz | Sonuç | Retransmit |
|---|---|---|
| iPhone 13 | **508 Mbps** | **0** |
| iPhone 15 | 478 Mbps | 1015 |

Sıfır retransmitli 508 Mbps, hattın temiz olduğu anlamına geliyor. 1015
retransmitli olan iPhone 15'ti — aynı noktada, aynı bantta. Yani o fark cihazdan
geliyordu, AP'den değil.

Portun README'sindeki Wi-Fi upload beklentisi **~58 MB/s (464 Mbps)** ve CPU
**~%6**. Ölçtüğümüz: **59.8 MB/s, CPU %5–7**. Yani spec'in tam üstünde.

---

## Wi-Fi download (AP → istemci)

Portun README'sindeki Wi-Fi download beklentisi, **PPE → WDMA → WED** yolu
üzerinden **~92–106 MB/s (736–848 Mbps)**, CPU %6–12.

Bu yol ancak cihaz **router mode**'dayken devreye giriyor.

| Mod | Sonuç |
|---|---|
| **Router mode** (NAT + DHCP, alt subnet) | **~850 Mbps** |
| Dumb AP, bridge mode | ~500 Mbps |

Router mode'daki ~850 Mbps, spec aralığının (736–848) tam üst ucunda ve ana
router'ın aynı telefonla verdiği ~750 Mbps'nin üzerinde. İki cihaz da EX530v,
yani fark donanım değil, **mod**.

---

## Neden bridge mode ~500'de kalıyor

Bunu net söylemek gerek: bu bir arıza değil, tasarım sonucu.

bridger'ın `flow.c` dosyasındaki koşul:

```c
if (!fdb_in->dev->br && !fdb_out->dev->br)
        bridger_nl_flow_offload_add(flow);
else
        bridger_nl_flow_offload_del(flow);
```

Dumb AP'de her uç bir bridge üyesi olduğu için kod hep `else` dalına giriyor.
Yani bridger bridged trafik için **bilinçli olarak** tc-flower kuralı üretmiyor
— o yol sadece *routed* trafik için. Bunun yerine yazılımsal eBPF redirect
kullanıyor:

```
lan1      ingress_bpf=1  egress_bpf=0
lan2      ingress_bpf=1  egress_bpf=0
lan3      ingress_bpf=1  egress_bpf=0
wan       ingress_bpf=1  egress_bpf=0
phy0-ap0  ingress_bpf=1  egress_bpf=0
phy1-ap0  ingress_bpf=1  egress_bpf=0
```

`bridger_input:[15] direct-action jited`, `cls_bpf` refcount 7. Çalışıyor, ama
yazılım olarak. Bu SoC'de yazılım köprüsü ~500 Mbps'de tavan yapıyor.

WED hardware path'ini bridged trafikte kullanmanın yolu yok, kısa bir yama
yazmadıkça. O yama da bakım yükü demek.

---

## NPU hakkında yanlış alarm

`/sys/kernel/debug/airoha_npu/status` şunu yazıyor:

```
firmware: unavailable
```

Bu **NPU'nun çalışmadığı anlamına gelmiyor**. EN7523 firmware'i
`GET_NPU_VERSION` komutunu implement etmiyor:

```c
.wlan_func_get = {
        ...
        [WLAN_FUNC_GET_WAIT_NPU_VERSION] = WLAN_FUNC_GET_WAIT_MAX,  /* yok */
}
```

Status dosyası `fw_version_valid` false olduğunda bu yazıyı basıyor, o da bu
SoC'de her zaman false. Yani dosya "sürüm bilinmiyor" diyor, "firmware yok"
demiyor.

Doğru kaynak NPU'nun kendi UART çıktısı (aynı konsola karışıyor):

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

Firmware yüklendi, dört çekirdek de boot etti, self-test'ler geçti, hardware NAT
istendi, iki radyo bandı da register oldu. NPU çalışıyor.

518 Mbps'de iki çekirdeğin %5–7'de kalması da bunu doğruluyor — eğer yazılım
forward etseydi bir çekirdek %100'de olurdu.

### `CONFIG_EXTRA_FIRMWARE` denemesi

Bir ara bu yazıyı "düzeltmek" için NPU firmware'ini `vmlinux` içine gömdük
(`CONFIG_EXTRA_FIRMWARE` + `target/linux/airoha/files/firmware/airoha/`).
Doğruladık: iki binary de tam olarak vmlinux içindeydi. Ama hiçbir şey
değişmedi, çünkü sorun yoktu. Bu yüzden bu fork'ta **yok**.

---

## Göz ardı edilebilir uyarılar

Bunlar normal, peşine düşmeyin:

```
airoha_wed1: error status=00080000
```

`MTK_WED_EXT_INT_STATUS_RX_DRV_INIT_WDMA_EN` (bit 19). mt7915 attach olurken,
henüz flow yokken bir kere düşüyor. Init event'i.

```
EN7523 PPE0 SRAM size mismatch: wrote 7, read 6, TB_CFG=e670fffc
Configuring PPE 0: SRAM entries 7, DRAM entries 4, stats entries -95
```

Bu satırlar **`NPU not attached`** durumunda, yani NPU dışındaki fallback
yolunda basılıyor. Negatif `stats entries` açıkça saçma bir okuma. Kozmetik;
ölçülen throughput'u etkilemiyor.

```
eeprom load fail, use default bin
Invalid MAC address, using random address ...
```

Kalibrasyon `misc` partition'ından okunamadığında düşüyor. Bu cihazda MAC ve
kalibrasyon doğru okunuyor; görürseniz `misc` erişimini kontrol edin.

---

## Wi-Fi hızının tavanını ne belirliyor

Ölçtüğümüz koşullarda:

```
channel 36 (5180 MHz), width: 80/160 MHz
signal: -75 dBm
tx bitrate: 720.6 Mbit/s  HE-MCS 7, NSS 2
expected throughput: 609 Mbps
delivered: 519 Mbps  (PHY'nin %72'si)
```

TCP over Wi-Fi'de PHY'nin %70–75'i normaldir: 802.11 framing ve ACK'ler ~%15,
TCP overhead ~%30 alıyor.

- **iPhone'lar 5 GHz'de 2×2 80 MHz.** AP 160 MHz sunsa da istemci 80'de
  kalıyor. Bu yüzden 160 MHz kanalı denemek iPhone'larla bir şey değiştirmiyor.
- `-75 dBm` bu AP için normal (2×2, dahili anten). Daha iyi bir sinyal daha
  yüksek MCS getirir.
- `TR/ETSI` regülasyonunda 5150–5250 sadece 80 MHz. 160 MHz için gerçekten
  uygun tek blok `5470–5725`. `channel 36` + `HE160` yarı-DFS bir kanala denk
  geliyor ve istemciler zaten 80'e düşüyor — `HE80` daha temiz.
