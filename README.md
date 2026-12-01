# Acer TravelMate — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-1-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **Acer TravelMate** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **Acer TravelMate P238-M P259-MG** | - | - | macOS | [Download 7z](https://github.com/ocboot/Acer-TravelMate-Hackintosh-EFI/releases/download/latest/Acer-TravelMate-P238-M-P259-MG-EFI.7z) · [Details](https://ocboot.com/acer-travelmate-p238-m-p259-mg-efi/) |

## Model Notes & BIOS Settings

### Acer TravelMate P238-M P259-MG

The stock ar9426 wireless card is unsupported; even if it could be driven, it would be too slow to browse properly, so it's not worth it.

Bluetooth does not work.

Trackpad does not work.

Possibly compatible:

TravelMate P238-MG

TravelMate P248-M / P248-MG

TravelMate P258-M / P258-MG

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/Acer-TravelMate-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
