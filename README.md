# ASUS TUF GAMING Z890-PLUS WIFI Hackintosh

Intel Z890 (Arrow Lake-S) desktop Hackintosh configuration based on OpenCore, running **macOS Sequoia 15.8.1 (24H32)** with **SMBIOS `MacPro7,1`**.

## System Overview

| Component | Specification |
|-----------|---------------|
| **Motherboard** | ASUS TUF GAMING Z890-PLUS WIFI |
| **Chipset** | Intel Z890 |
| **CPU** | Intel Core Ultra 7 265K (Arrow Lake-S, 20 cores) |
| **Memory** | 64 GB (2 × 32 GB) Corsair DDR5-4800 (`CMK5X32G2B60Z38A2`) |
| **GPU** | NVIDIA GeForce RTX 3060 12 GB (`10DE:2487`) via [NullMoth NVIDIA macOS Driver](https://github.com/nullmoth/nvidia-macos-driver) v3.4.1 |
| **Audio** | Realtek ALC1168 (`AppleALC`, `alcid=89`) + NVIDIA Display Audio (`NMHDA.kext`) |
| **Ethernet** | Intel I226-V 2.5GbE (`8086:125C`, `AppleIGC.kext`) |
| **Wi-Fi / Bluetooth** | Intel Wi-Fi (`itlwm.kext` + `ForbiddenItlwm.kext`) / Intel Bluetooth (`IntelBluetoothFirmware.kext`, `IntelBTPatcher.kext`, `BlueToolFixup.kext`, `BTLEAdvFixup.kext`) |
| **Thunderbolt 4 / USB4** | Intel Arrow Lake-S USB4 Host Router (`8086:7EC2` `TDM0@D,2`, `TRP0/TRP1` `8086:7EC4/7EC5`) via [OpenUSB4.kext](https://github.com/yuanshuai2017/OpenUSB4) (`v0.9.0-beta.1`) |
| **Firmware** | UEFI (OpenCore) |
| **BIOS Version** | 2401 (Released 2025-09-12) |

## Storage

| Drive | Controller | Model |
|-------|-----------|-------|
| NVMe #1 | Lexar NM790 | GLOWAY YCQ2TNVMe-M.2/80 |
| NVMe #2 | Lexar NM790 | Lexar SSD ARES 4TB |
| NVMe #3 | Crucial 2550 | CT1000P3PSSD8 (Crucial P3 Plus) |

## Display

| Monitor | Connection | Resolution |
|---------|-----------|------------|
| X27 Fusion | DisplayPort (RTX 3060) | 3840 × 2160 (4K UHD) |
| RV100 (LG) | HDMI (RTX 3060) | 3840 × 2160 (4K UHD) |

## Thunderbolt 4 / USB4 ([OpenUSB4.kext](https://github.com/yuanshuai2017/OpenUSB4))

- Native macOS Software Connection Manager ([OpenUSB4.kext](https://github.com/yuanshuai2017/OpenUSB4) `v0.9.0-beta.1`, upstream merged Z890 Arrow Lake-S support) for the onboard Z890 USB4 NHI (`8086:7EC2`).
- Supports 40 Gb/s dual-lane link, PCIe tunneling (`TRP0`/`TRP1`), native **Thunderbolt Bridge (`bridge0` / `en3` with TSO4)**, and native **System Information → Thunderbolt/USB4** (`SPThunderboltDataType`) reporting.
- Fixed kernel prelink loading on macOS 15 (`-fno-use-cxa-atexit`), eliminated unnecessary TX descriptor interrupts, and added USB4 `Notification ACK` handling to prevent downstream HotPlug event storms.
- Emergency kill switches in `boot-args`: `-openusb4_off` (disable driver) / `-openusb4_nonet` (disable Thunderbolt IP bridge).

## Key Kexts & ACPI

- **ACPI**: `SSDT-EC.aml`, `SSDT-PLUG-ALT.aml`, `SSDT-RTCAWAC.aml`, `SSDT-SBUS.aml`, `SSDT-USB-Reset.aml`, `SSDT-USBX.aml`
- **Core Kexts**: `Lilu`, `VirtualSMC` (`SMCProcessor`, `SMCSuperIO`), `WhateverGreen`, `CpuTopologyRebuild`, `RestrictEvents`, `AMFIPass`, `NVMeFix`, `AppleMCEReporterDisabler`
- **Audio / Network / USB / TB4**: `AppleALC`, `NMHDA`, `AppleIGC`, `itlwm`, `ForbiddenItlwm`, `BlueToolFixup`, `BTLEAdvFixup`, `IntelBluetoothFirmware`, `IntelBTPatcher`, `USBToolBox`, `UTBMap_for_Tahoe`, `OpenUSB4`

## Memory Stability Fix (`0x180000000` UEFI/CBMR)

- Under heavy memory pressure (e.g., writing 10+ GB files to NVMe), macOS may hit leftover UEFI firmware/CBMR pages around physical address `0x180000000` (`0x180000000`–`0x180028FFF`), causing `vm_page_validate_no_references @vm_resident.c:731` or `PTE Corruption @pmap.h:478` panics.
- Fixed with dual protection in OpenCore:
  1. **`UEFI -> ReservedMemory`**: reserves `0x180000000` (`Size = 0x100000`, 1 MiB, `Type = Reserved`) so macOS never allocates those pages.
  2. **`UEFI -> Drivers -> LegionCbmrFix.efi`** ([WTLLegionCbmrFix v1.0.0](https://github.com/watchthelight-labs/WTLLegionCbmrFix)): unloads any `cbmr_driver.efi` image before macOS boots and reserves its range.
- Verified with ~150 GB continuous large-file writes (10 × 15 GB) with zero panics.

## Known Issues

- **Thunderbolt hot-replug freeze with NullMoth NVIDIA driver (`NVRM 3.4.1`)**:
  - Cold boot with Thunderbolt devices connected works normally, and unplugging works cleanly.
  - Replugging a Thunderbolt device causes `IOPCIFamily` to expand `TRP1`'s bus range (`4:5 -> 4:8`) and rewrite `Bridge Command` on sibling root port `RP01 (0:6:0)` (where the RTX 3060 resides), which triggers `NVRM` (`STUB nv_schedule_uvm_isr` → `NVAccel: CE copy TIMED OUT`) and freezes `WindowServer`.
  - Tracked upstream at [nullmoth/nvidia-macos-driver#769](https://github.com/nullmoth/nvidia-macos-driver/issues/769). Workaround: connect Thunderbolt devices before booting until fixed in `NVRM`.
- **S3 sleep stall with NullMoth NVIDIA driver (`NVRMFB 3.4.1`)**:
  - Tracked upstream at [nullmoth/nvidia-macos-driver#618](https://github.com/nullmoth/nvidia-macos-driver/issues/618) (`WindowServer timed out 30000 ms` + `IOGraphicsFamily` 90s ACK stall).

## BIOS Settings

- Secure Boot: **Disabled**
- Above 4G Decoding: **Enabled**
- Firmware Type: UEFI (x64-based)

## Screenshots

![Z890 Hackintool Misc](ScreenShots/Z890-Hackintool-Misc.png)

## Reference

- Hardware profile exported from [Report.json](Report.json)
- macOS System Information snapshot: [Mac Pro.spx](Mac%20Pro.spx)
