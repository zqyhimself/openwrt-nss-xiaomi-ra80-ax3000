# Xiaomi Router AX3000 (RA80) — Hardware Variants & Flashing Guide

This document supplements [README.ipq50xx.md](README.ipq50xx.md) with hardware-verified notes for the **Xiaomi Router AX3000 (RA80)**.

## 1. Choosing the right image (`xiaomi_ra80` vs `xiaomi_ra80-4bit`)

Retail RA80 units ship with different SPI-NAND flash chips that use incompatible QPIC ECC geometries in stock U-Boot:

| Device target | SPI-NAND example | JEDEC ID | `NAND_READ_ID` (`0x079b0040`) | OOB size | `NAND_DEV0_ECC_CFG` (`0x079b0028`) | ECC strength |
|---|---|---|---|---|---|---|
| `xiaomi_ra80` | GigaDevice `GD5F1GQ5REYIG` | `c8 41` | `0x....41c8` | 128 B | `ECC_MODE=1` | 8-bit BCH (`nand-ecc-strength = <8>`) |
| `xiaomi_ra80-4bit` | ESMT `F50D1G41LB` | `c8 11 7f 7f` | `0x7f7f11c8` | 64 B | `0x42040700` (`ECC_MODE=0`, 7 parity B/CW) | 4-bit BCH (`nand-ecc-strength = <4>`) |

Using an 8-bit ECC image on a 64-byte OOB ESMT flash prevents Linux `qcom_snand` from mounting the UBI `rootfs` partition, leaving the router stalled early during boot (solid amber/red LED).

### Check your router before flashing (from stock SSH)

```sh
# 1. Read QPIC NAND_READ_ID and NAND_DEV0_ECC_CFG
devmem 0x079b0040 32
devmem 0x079b0028 32

# 2. Check MTD OOB size and kernel NAND log
cat /proc/mtd
dmesg | grep -iE 'nand|esmt|gigadevice|spi'
```

- Decode `NAND_DEV0_ECC_CFG` bits `[5:4]` (`ECC_MODE`):
  - `0` -> **4-bit BCH** (`0x42040700` on ESMT `F50D1G41LB`) -> flash **`xiaomi_ra80-4bit`**
  - `1` -> **8-bit BCH** -> flash **`xiaomi_ra80`**

---

## 2. Initial installation from stock firmware (dual-slot safe flow)

The RA80 uses a dual-slot layout (`rootfs` = slot `0`, `rootfs_1` = slot `1`). Always keep the untouched stock firmware in the other slot for instant rollback.

### Step 1: Enable SSH & back up stock partitions

1. Enable SSH on stock MiWiFi firmware (e.g., via `xmir-patcher`).
2. Back up at least `0:ART`, `bdata`, `0:APPSBLENV`, `0:APPSBL`, and both `rootfs` / `rootfs_1` partitions over SCP/SSH before modifying flash, and store the backups offline.

### Step 2: Check which slot stock is currently running

```sh
cat /proc/cmdline
nvram get flag_boot_rootfs
nvram get flag_last_success
```

- If stock is running from `ubi.mtd=rootfs` (slot `0`), flash OpenWrt to **`rootfs_1`** (slot `1`), and vice versa.

### Step 3: Write `squashfs-factory.ubi` to the inactive slot

Check the MTD device corresponding to the inactive slot in `/proc/mtd` (commonly `mtd18` = `rootfs`, `mtd19` = `rootfs_1`):

```sh
# Example when stock is on slot 0 (rootfs) and target is slot 1 (rootfs_1 = /dev/mtd19)
ubidetach -p /dev/mtd19 2>/dev/null || true
ubiformat /dev/mtd19 -y -f /tmp/openwrt-qualcommax-ipq50xx-xiaomi_ra80-4bit-squashfs-factory.ubi
```

> Adjust `mtd19` and the image filename (`xiaomi_ra80` vs `xiaomi_ra80-4bit`) to match your `/proc/mtd` and flash ECC check.

### Step 4: Boot the newly flashed slot via stock `bootmiwifi`

Disassembly of stock `APPSBL` (`bootmiwifi`) shows how the Xiaomi bootloader picks the next slot:

- When `flag_ota_reboot=1` **and** `flag_boot_success=1`, `bootmiwifi` boots `1 - flag_last_success`.
- When `flag_ota_reboot=1` **and** `flag_boot_success=0`, `bootmiwifi` immediately treats the OTA as failed and falls back to `flag_last_success` without attempting the new slot.

To switch cleanly while keeping your stock slot (`STOCK_SLOT`, `0` or `1`) and target OpenWrt slot (`TARGET_SLOT`, `1 - STOCK_SLOT`):

```sh
nvram set flag_last_success=$STOCK_SLOT
nvram set flag_boot_rootfs=$TARGET_SLOT
nvram set flag_ota_reboot=1
nvram set flag_boot_success=1
nvram set flag_try_sys1_failed=0
nvram set flag_try_sys2_failed=0
nvram set boot_wait=on
nvram set uart_en=1
nvram commit
reboot
```

Once OpenWrt finishes booting, `/etc/init.d/bootcount` automatically confirms the active slot (`flag_boot_rootfs=$TARGET_SLOT`, `flag_last_success=$TARGET_SLOT`, `flag_boot_success=1`, `flag_ota_reboot=0`).

---

## 3. Switching back to stock firmware

As long as you have not overwritten the original stock slot, you can switch back from OpenWrt SSH (replace `<STOCK_SLOT>` with `0` or `1`):

```sh
fw_setenv flag_boot_rootfs <STOCK_SLOT>
fw_setenv flag_last_success <STOCK_SLOT>
fw_setenv flag_boot_success 1
fw_setenv flag_ota_reboot 0
fw_setenv flag_try_sys1_failed 0
fw_setenv flag_try_sys2_failed 0
reboot
```

---

## 4. Summary of RA80 fixes in this fork

1. **2.4 GHz BDF fix (`package/firmware/ipq-wifi/files/board-xiaomi_ra80.ipq5018`)**: Cleared raw BDF offset `0x45c` (`0x03` -> `0x00`) and updated checksum (`0x0a`: `0x6dc6` -> `0x6dc5`, `xor16 == 0xffff`), preventing the `WLAN.HK.2.7.0.1-01744` Q6 remoteproc `phyrf_bdf.c` assertion during 2.4 GHz radio initialization.
2. **4-bit BCH ECC target (`xiaomi_ra80-4bit`)**: Factored common DTS into `ipq5018-xiaomi-ra80.dtsi` and added `xiaomi_ra80-4bit` (`nand-ecc-strength = <4>`) for 64-byte OOB SPI-NAND units (e.g. ESMT `F50D1G41LB`), while preserving 8-bit ECC on `xiaomi_ra80`.
3. **Dual-slot boot confirmation (`bootcount`)**: Registered `xiaomi,ra80` and `xiaomi,ra80-4bit` in `/etc/init.d/bootcount` and included RA80 `squashfs-factory.ubi` artifacts in the `256m` CI release workflow.

---

## 5. Runtime tuning & hardware-verified notes

1. **256 MiB memory & fraglist GRO protections (applied automatically on first boot)**:
   - `15_cr8806_ecm_gro_list` now includes `xiaomi,ra80` and `xiaomi,ra80-4bit` (`ecm.general.disable_gro_list='1'`), preventing order-3 `kmalloc-4k` slab pinning across bursts of new flows.
   - `16_ipq50xx_256m_vm_tuning` writes `vm.min_free_kbytes=4096` to `/etc/sysctl.d/20-ipq50xx-256m.conf` on `< 300 MiB` RAM units (OpenWrt's default `16384` reserves ~10% of the ~170 MiB usable RAM and triggers premature `kswapd`/compaction).
2. **SQM (`nss-edma.qos`) with PPPoE**: On RA80 (`qca-8021q` DSA + PPPoE on `wan`), enabling download shaping (`ifb@wan`) triggers NSS `12.2-156` `pppoe_short_packet_length` exceptions and flushes >90% of NSS IPv4/IPv6 rules. Set `sqm.wan.download='0'` and use upload-only NSS SQM to retain full gigabit PPPoE download hardware offload.
3. **CPU clock & NSS TX checksum**: Setting `pbuf.opt.scaling_max_freq='1008000'` keeps the SoC at its rated 1008 MHz clock for maximum stability while NSS handles forwarding; `nss.general.fw_csum='1'` offloads router-originated TX checksums.
4. **2.4 GHz observation**: Hardware `pdev_stats` on `phy0` (2.4 GHz) showed high `RX clear` occupancy and `PDEV resets` compared to a clean `phy1` (5 GHz) control; separating the 2.4 GHz / 5 GHz SSIDs or investigating 2.4 GHz BDF/RF interference further is recommended.
