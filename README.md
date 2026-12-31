# Mainline Linux for MediaTek MT6993 (Dimensity 9500)

![MediaTek Dimensity 9500 (MT6993)](docs/mt6993-banner.svg)

Feature status on the vivo X300 Pro: [STATUS.md](https://github.com/EgorGDPS/linux-mt6993-vivo-x300pro/blob/linux-7.4/STATUS.md)

> ⚠️ **Disclaimer:** This is an unofficial hobby port with no warranty. Flashing it, or changing the bootloader, can
> lose data or leave the phone unable to start. You do it at your own risk. It is not affiliated with
> or endorsed by vivo or MediaTek.

> **Branch `linux-7.4`: for Linux `v7.4-rc7` only.** Each kernel version has its own branch.
> Linux 7.3 is retired (branch `linux-7.3`, unmaintained).
> `files/` holds only files that kernel does not have; every change to an existing file is in `patches/`.
>
> Ported from 7.3 and **boots on PD2502; GPU, Wi-Fi and 5G work. Still being tested.** The MediaTek vendor Wi-Fi driver used
> on PD2502 is not part of this repository and needs small changes for 7.4 (key callbacks,
> `ndo_do_ioctl`).

Generic SoC bringup overlay and patchset for **MediaTek MT6993 (Dimensity 9500)** targeting mainline Linux 7.x (`arm64`).

Board-specific device trees, panel/touchscreen drivers, and boot-image packing live in separate device repositories such as [linux-mt6993-vivo-x300pro](https://github.com/EgorGDPS/linux-mt6993-vivo-x300pro).

## Included SoC Support

- **SoC DTSI (`mt6993.dtsi`)**: 8-core CPU topology, GICv3, UART, clocks, pinctrl, SPI, SPMI/PMIF + MT6379/MT6661 PMICs, UFS, USB (MTU3 + eUSB2 repeater), GPUEB mailbox, `gpufreq`/GHPM power domain, Mali-G1-Ultra (`panthor`), and command-mode DSI `simplefb_flush` bridge
- **Clocks**: `clk-mt6993-{apmixed,topckgen,vlpckgen,peri,pd,mfg}`
- **Pinctrl**: `pinctrl-mt6993` + `mt6993-pinfunc.h`
- **GPU & DVFS**:
  - `panthor` Mali-G1-Ultra (`0xe880`, Arch 14.8) with combined `IRQAW` (`GIC_SPI 731`) and CSF firmware (`arm/mali/arch14.8/mali_csffw.bin`)
  - `mtk-mfg-pmdomain` with MT6993 GPUEB/GHPM (`spm-mfg0` + `clk_cfg_6` mux/gate) and 57-step OPP table (`390..1716 MHz`)
- **CPU power**: frequency scaling (`mediatek-cpufreq-hw`), idle states, temperature sensors (`mt6993_lvts`) with thermal limits. One core at full speed heats up faster than the limits can react, so cap the top speeds as well
- **Clock and suspend**: MT6687 real-time clock (`rtc-mt6687`); suspend-to-idle with wake by alarm or power key
- **Display bringup**: `mt6993_simplefb_flush` command-mode DSI bridge (including clearing LK's secondary `ovl_exdma4` overlay buffer)
- **Cellular modem**: MD1 boot, CCIF and DPMAIF data path with a ModemManager plugin ([modem/](modem/README.md))
- **Hardware video and memory speed**: V4L2 decoder (H.264, HEVC, VP9, AV1) and encoder (H.264, HEVC) on the VCP helper processor, and DVFSRC for core voltage and memory speed, as modules outside the kernel tree ([video/](video/README.md))
- **Early boot & debug**: ARM64 EL2/GCS/TCR2/PIE guards and `mt6993_early_ramoops` earlycon

## Device-Specific Reference Patches

Some hardware blocks depend on board-specific wiring or battery cell characteristics and are intentionally kept out of this generic SoC tree. Reference implementations tested on **vivo X300 Pro (`PD2502`)** are available in [linux-mt6993-vivo-x300pro](https://github.com/EgorGDPS/linux-mt6993-vivo-x300pro):

- **MT6379 Charger & USB-PD (`mt6379-charger.c`, `pd2502-tcpm.h`)**: This repo includes the generic MT6379 charger/gauge driver. Battery-specific OCV/IR calibration (e.g., 4.52 V Si-C pack) and board-specific USB-PD/TCPM wiring can be referenced in [linux-mt6993-vivo-x300pro](https://github.com/EgorGDPS/linux-mt6993-vivo-x300pro).
- **MT6653 Wi-Fi PCIe Power/Reset Sequence (`0016-pci-mediatek-gen3-pd2502-wifi-power-reset-sequence.patch`)**: Different MT6993 boards wire their own GPIOs for `WF_RST_B` (`wf-rst-gpios`), `PMIC_EN`, and `DFD` (`dfd-gpios`) during `pcie-mediatek-gen3` power-up. See the PD2502 patch in [linux-mt6993-vivo-x300pro](https://github.com/EgorGDPS/linux-mt6993-vivo-x300pro) as a reference for adapting the reset/power sequence to other MT6993 devices.
- **Bootloader**: For booting mainline kernels on MT6993, see [uniLoader-mt6993](https://github.com/EgorGDPS/uniLoader-mt6993) (`mt6993_generic_defconfig` and `pd2502_defconfig`).

## Usage

```bash
git clone --depth 1 --branch v7.4-rc7 https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git linux-mainline
./scripts/apply_tree.sh linux-mainline

make -C linux-mainline ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- defconfig
linux-mainline/scripts/kconfig/merge_config.sh -m -O linux-mainline \
  linux-mainline/.config linux-mainline/arch/arm64/configs/mt6993.config
make -C linux-mainline ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- olddefconfig
make -C linux-mainline ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- -j$(nproc) Image
```

## EL1, EL2 and KVM

One kernel image boots at either exception level. The bootloader decides which:
with GenieZone active Linux starts at EL1; with a patched `lk` that disables the
`/trusty` and `/hypervisor` nodes (so GenieZone is skipped) it starts at EL2 and
KVM is available. No kernel or configuration change is needed to switch.

Tested on the Vivo X300 Pro (PD2502), Linux 7.4-rc7:

| | EL1 | EL2 |
|---|---|---|
| KVM | not available (expected) | works: a test guest ran on all 8 cores |
| Wi-Fi | works | works |
| 4G/5G data | works | works |
| GPU (panthor) | driver starts, desktop runs | works |
| Touch, haptics, torch, backlight | drivers start, not tried by hand | work |
| Battery and charger | reported, charging | reported, charging |
| Speakers | sound card appears, not listened to | sound card appears, not listened to |

CPU frequency scaling, thermal limits, the hardware clock and suspend were tested at EL2 only. SMS works;
calls work with sound on 4G (VoLTE), 3G and 2G.

**Changing the bootloader can leave the phone unable to start.** Keep a copy of
the current `lk` partition of the slot you change, and keep a working second slot.
