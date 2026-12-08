[English](wifi-offload.md) · **Türkçe**

# EX530v'de Wi-Fi offload (EN7523 + MT7916)

## Stok firmware ne yapıyor

Stok şu sırayla yüklüyor: `hw_nat.ko`, `npu.ko` (+ `/userfs/npu_rv32.bin`,
`npu_data.bin`), `hostadpt.ko`, `mt_whnat.ko`, ardından `WHNAT=1` ile `mt7916_ap.ko`.
`config.sdk` içinde `TCSUPPORT_NPU_WIFI_OFFLOAD=y`.

| Yön | Stok yol |
|---|---|
| Wi-Fi -> WAN (upload) | MT7916 RX ring -> **NPU** (RXD ring, DRAM'de block-ack reorder) -> QDMA -> PPE -> GDM |
| WAN -> Wi-Fi (download) | GDM -> **PPE -> WDMA -> WED (WHNAT) -> PCIe -> MT7916**, CPU yok |

Bir flow'un ilk paketleri yine CPU'dan geçiyor. Wi-Fi sürücüsü bunlardan birini
gönderdiğinde `mt_whnat.ko` içindeki `wifi_tx_tuple_add()`, WHNAT magic'i `0x7615` ile
`ra_sw_nat_hook_tx(skb, info, 0x7615)` çağırıyor. Sonra `hw_nat.ko` içindeki
`PpeSetPortInfo()` FOE girdisini yazıyor (stok modüller `objdump` ile decode edildi):

| FOE alanı | Değer |
|---|---|
| `ib2` PSE port | 3 |
| `ib2` PSE_QOS | 1 |
| `ib2` NBQ | `ring` = `band \| wed_index << 1` |
| `data` CHANNEL (bit 15:11) | `6 + ring` |
| `data` SHAPER_ID (bit 23:16) | `0x7f` |
| `l2.etype` (WINFO) | `bss \| wcid << 6` |

Stok firmware'in WHNAT'e vermediği flow'lar (magic `0x7274`, düz WLAN) `dp=0` ve bir RX
ring (5/6) ile bağlanıp `PpeWifiFastTxHandler` içinde CPU tarafından forward ediliyor.

## Bu port ne yapıyor

| Yön | OpenWrt yolu |
|---|---|
| Wi-Fi -> WAN | MT7916 RX ring -> **NPU** (OpenNPU KITE firmware) -> QDMA0 TX ring 6 -> PPE -> GDM |
| WAN -> Wi-Fi | GDM -> **PPE -> WDMA -> WED -> MT7916**, yukarıdaki stok FOE layout'u ile (varsayılan) |
| WAN -> Wi-Fi, fallback | PPE -> CDM1 -> `airoha_eth` fast path -> mt76 -> WED TX ring (`en7523_wdma_bind=0`) |

Mainline/fork sürücüsü Wi-Fi flow'larını PSE port 3'e bağlıyordu, ama WED index'ini
NBQ'ya koyup CHANNEL ve SHAPER'ı 0'da bırakıyordu, üstelik farklı bir WINFO formatıyla.
WDMA hiçbir zaman frame almadı.

### Ölçülen (2 GB, sunucu WAN tarafında, istemci 5 GHz HE80/160)

| Downstream mod | Throughput | CPU |
|---|---|---|
| PPE -> WDMA -> WED (varsayılan) | 92-106 MB/s | iki çekirdek %6-12 |
| CDM1 fast path | 57-67 MB/s | iki çekirdek ~%70 |
| yazılım forwarding | ~60 MB/s | bir çekirdek %100 |

WDMA download sırasında WED WDMA RX ring index'leri (`wed1` içinde `0x918`/`0x91c`)
dönerken fast path ve yazılım TX sayaçları sıfırda kalıyor.

## NPU bring-up notları

- `en7523.dtsi` içinde `compatible = "airoha,en7523-npu"` var. Fork'un 930-228 patch'inden
  sonra sürücü `airoha,airoha_en7523-npu` ile eşleşiyor, dolayısıyla NPU hiç bağlanmıyordu.
  Board DTS compatible'ı override ediyor.
- Firmware OpenNPU (`airoha-en7523-kite-npu-firmware`, kaynaktan derleniyor):
  `airoha/en7523_kite_npu_rv32.bin` + `_data.bin` (NPU UART'ında `OpenNPU v8.0.0_KITE`).
- mt76 NPU patch'i (`0301`) `enum airoha_npu_wlan_chip` (`NONE=0, MT7915, MT7915_DBDC,
  MT7916`) ve 4 argümanlı `check_skb_reason` (mt76 `0302`) gerektiriyor.
- OpenNPU identity command ID'leri kullanıyor; EN7523 tablosu
  `WLAN_FUNC_SET_WAIT_HWNAT_INIT`'i blokluyordu (`-EOPNOTSUPP`, mt7915e probe -95 ile
  düştü). Kernel `9993`.
- Firmware **QDMA0 TX ring 6 ve TX IRQ queue 1**'i devralıyor. `airoha_eth` bunlara asla
  queue etmemeli, reap etmemeli, resetlememeli ve `ifdown` sırasında QDMA engine'i
  durdurmamalı. Aksi halde `QDMA DMA engine busy timeout` ve Ethernet TX durur.
  Kernel `9994`.
- NPU çalışırken `wed_enable=0` AP'leri beacon'lar durumda bırakır ama sağır eder.
  `options mt7915e wed_enable=1` kalsın; `uci-defaults/90-ex530v-wed` eski imajlardan
  kalan config'leri düzeltiyor.
- WED bağlıyken netfilter forward yolu `br-lan`'da durabilir; PPE Wi-Fi portunu kendisi
  çözüyor. Kernel `9995` (aynı zamanda stok WHNAT FOE layout'u).

## Ayar düğmeleri ve debug

```sh
P=/sys/module/airoha_eth/parameters
cat $P/en7523_wdma_bind            # 1 = PPE -> WDMA -> WED (varsayılan), 0 = CDM1 fast path
ls  $P/en7523_wdma_*               # port, qos, nbq_base, chan_base, shaper, winfo (stok varsayılanları)
cat $P/en7523_wifi_fp_*            # fast path sayaçları
echo 2 > $P/en7523_wifi_fastpath   # flow bind'larını logla (wdma bind: ib2/data/winfo)
cat /sys/kernel/debug/ppe/bind     # bağlı PPE girdileri (Wi-Fi: ib2=...263, data=007f4800 civarı)
cat /sys/kernel/debug/airoha_npu/{status,rings,counters}
cat /sys/kernel/debug/ieee80211/phy0/mt76/npu_rx
cat /sys/kernel/debug/wed1/txinfo
```

WED register okumak: `echo $((0x918)) > /sys/kernel/debug/wed1/regidx; cat /sys/kernel/debug/wed1/regval`.
