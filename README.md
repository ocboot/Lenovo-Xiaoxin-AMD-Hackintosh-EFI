# Lenovo Xiaoxin AMD — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-AMD-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-11-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **Lenovo Xiaoxin AMD** (Laptop, AMD).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **Lenovo Xiaoxin 15ARE 2020** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Xiaoxin-AMD-Hackintosh-EFI/releases/download/latest/Lenovo-Xiaoxin-15ARE-2020-EFI.7z) · [Details](https://ocboot.com/lenovo-xiao-xin-15are-2020-efi/) |
| **Lenovo Xiaoxin Air 14+ ACN 2021 Ryzen** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Xiaoxin-AMD-Hackintosh-EFI/releases/download/latest/Lenovo-Xiaoxin-Air-14-ACN-2021-Ryzen-EFI.7z) · [Details](https://ocboot.com/lenovo-xiaoxin-air-14-plus-acn-2021-efi/) |
| **Lenovo Xiaoxin Air 14ALC 2021** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Xiaoxin-AMD-Hackintosh-EFI/releases/download/latest/Lenovo-Xiaoxin-Air-14ALC-2021-EFI.7z) · [Details](https://ocboot.com/lenovo-xiao-xin-air-14alc-2021-efi/) |
| **Lenovo XiaoXin Air 14ARE 2020** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Xiaoxin-AMD-Hackintosh-EFI/releases/download/latest/Lenovo-XiaoXin-Air-14ARE-2020-EFI.7z) · [Details](https://ocboot.com/lenovo-xiaoxin-air-14are-2020-efi/) |
| **Lenovo XiaoXin Air 14ARR** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Xiaoxin-AMD-Hackintosh-EFI/releases/download/latest/Lenovo-XiaoXin-Air-14ARR-EFI.7z) · [Details](https://ocboot.com/lenovo-xiaoxin-air-14arr-efi/) |
| **Lenovo Xiaoxin Air 15ALC 2021** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Xiaoxin-AMD-Hackintosh-EFI/releases/download/latest/Lenovo-Xiaoxin-Air-15ALC-2021-EFI.7z) · [Details](https://ocboot.com/lenovo-xiao-xin-air-15alc-2021-efi/) |
| **Lenovo Xiaoxin Pro 13ARE 2020 & IdeaPad S540 13ARE** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Xiaoxin-AMD-Hackintosh-EFI/releases/download/latest/Lenovo-Xiaoxin-Pro-13ARE-2020-IdeaPad-S540-13ARE-EFI.7z) · [Details](https://ocboot.com/lenovo-xiaoxin-pro-13are-ideapad-s540-13are-efi/) |
| **Lenovo Xiaoxin Pro 14ACH 2021** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Xiaoxin-AMD-Hackintosh-EFI/releases/download/latest/Lenovo-Xiaoxin-Pro-14ACH-2021-EFI.7z) · [Details](https://ocboot.com/lenovo-xiao-xin-pro-14ach-2021-efi/) |
| **Lenovo Xiaoxin Pro 16ACH 2021** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Xiaoxin-AMD-Hackintosh-EFI/releases/download/latest/Lenovo-Xiaoxin-Pro-16ACH-2021-EFI.7z) · [Details](https://ocboot.com/lenovo-xiao-xin-pro-16ach-2021-efi/) |
| **Lenovo Xiaoxin Pro-13API 2019** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Xiaoxin-AMD-Hackintosh-EFI/releases/download/latest/Lenovo-Xiaoxin-Pro-13API-2019-EFI.7z) · [Details](https://ocboot.com/lenovo-xiao-xin-pro-13api-2019-efi/) |
| **Lenovo XiaoXin-14API Lite 2019** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Xiaoxin-AMD-Hackintosh-EFI/releases/download/latest/Lenovo-XiaoXin-14API-Lite-2019-EFI.7z) · [Details](https://ocboot.com/lenovo-xiaoxin-14api-2019-efi/) |

## Model Notes & BIOS Settings

### Lenovo Xiaoxin 15ARE 2020

Disable Secure Boot in the BIOS.

### Lenovo Xiaoxin Air 14+ ACN 2021 Ryzen

Lenovo Xiaoxin Air 14 Plus 2021 Ryzen Edition

Compatible models: IdeaPad 5 Pro 14ACN6

### Lenovo Xiaoxin Air 14ALC 2021

Known Issues:

1. No hardware acceleration, though it handles 4K 60fps video playback without trouble.

2. Internal microphone does not work.

3. Newer versions of QQ stutter when opened.

4. The stock SSD on this model is likely a Samsung PM981, which is unsupported on Hackintosh and must be replaced.

### Lenovo XiaoXin Air 14ARE 2020

Replaced the Wi-Fi card with a DW1560; AirDrop, Handoff, and related features work.

### Lenovo XiaoXin Air 14ARR

The trackpad does not work.

This model is relatively difficult to install.

### Lenovo Xiaoxin Air 15ALC 2021

Runs macOS Sonoma 14.4 effortlessly. Most features are well-supported, including the trackpad and Bluetooth, making it fine for daily office work and entertainment.

### Lenovo Xiaoxin Pro 13ARE 2020 & IdeaPad S540 13ARE

Disable Secure Boot in the BIOS.

Because AMD laptops are very difficult to Hackintosh, this EFI may not be 100% compatible depending on BIOS version, macOS version, and other factors. Make sure your hardware configuration matches and install macOS Ventura 13.5.

macOS Sonoma and Sequoia 15 can also be installed, though Ventura is still recommended.

Xiaoxin Pro 13ARE 2020 & IdeaPad S540 13ARE

Replaced Wi-Fi card with an Intel AX210.

Be sure to update to the latest BIOS version!

### Lenovo Xiaoxin Pro 14ACH 2021

Installing macOS on AMD laptops is relatively complex; it is recommended to consult online guides beforehand.

### Lenovo Xiaoxin Pro 16ACH 2021

This EFI is for the Xiaoxin Pro 16ACH 2021 variant with the GTX 1650 dGPU; variants without a dGPU can also use it.

Disabling the USB controller is no longer required for installation.

The trackpad works.

External display output works, though high refresh rates are not supported.

### Lenovo Xiaoxin Pro-13API 2019

The Xiaoxin Pro AMD laptop has specs similar to earlier models, just a different model number. This machine is fairly Hackintosh-compatible and the trackpad works. However, the 4-core CPU performance is somewhat modest, though fine for everyday office work and entertainment.

The Wi-Fi card is an Intel AX200 (not sure what the original one was); Intel Wi-Fi cards are supported.

### Lenovo XiaoXin-14API Lite 2019

The tricky part on this machine is SATA detection. There is no such issue when installing onto an M.2 SSD, so please use a compatible M.2 drive.

For the 4-core CPU, macOS Ventura 13 is recommended.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/Lenovo-Xiaoxin-AMD-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
