# Lenovo-Ideapad-L340-Ryzen-7-Hackintosh-OpenCore-EFI
Working macOS OpenCore EFI for Lenovo Ideapad L340-15API ( AMD Ryzen 7 3700U )
# Lenovo IdeaPad L340-15API Hackintosh (OpenCore EFI)

![macOS](https://img.shields.io/badge/macOS-Sonoma%2014.x%20(Stable)-blue?style=flat-square&logo=apple)
![OpenCore](https://img.shields.io/badge/Bootloader-OpenCore-green?style=flat-square)
![CPU](https://img.shields.io/badge/CPU-AMD%20Ryzen%207%203700U-orange?style=flat-square&logo=amd)
![Latest Release]([https://img.shields.io/github/v/release/<your-username>/Lenovo-IdeaPad-L340-15API-Ryzen-7-3700U-Hackintosh-OpenCore-EFI?style=flat-square&color=brightgreen](https://github.com/BlackPantherSL/Lenovo-Ideapad-L340-Ryzen-7-Hackintosh-OpenCore-EFI/releases/tag/v1.0.0))

Stable, daily-driver **OpenCore EFI** configuration for the **Lenovo IdeaPad L340-15API** powered by an **AMD Ryzen 7 3700U** processor and **Radeon RX Vega 10** integrated graphics. Tested and verified stable up to **macOS Sonoma**.

---

## 💻 Hardware Specifications

| Component | Specification |
| :--- | :--- |
| **Laptop Model** | Lenovo IdeaPad L340-15API |
| **CPU** | AMD Ryzen 7 3700U (4 Cores / 8 Threads, Zen+) |
| **iGPU** | AMD Radeon RX Vega 10 (Graphics Acceleration via NootedRed) |
| **RAM** | 8GB DDR4 |
| **Audio Codec** | Realtek ALC257 (Fixed via AppleALC) |
| **Wi-Fi / Bluetooth** | Realtek RTL8821CE (PCIe Wi-Fi / USB Bluetooth) |
| **Ethernet** | Realtek RTL8111 Gigabit Ethernet |
| **Storage** | NVMe SSD / SATA HDD |
| **Max Tested OS** | macOS Sonoma (Stable) |

---

## ✅ What Works & ❌ Known Issues

### Working
* **Graphics Acceleration:** Full QE/CI hardware acceleration on Radeon RX Vega 10 (`NootedRed.kext`).
* **Wi-Fi (Realtek RTL8821CE):** Native macOS Wi-Fi menu support, auto-join, and sleep/wake reconnection without third-party client apps.
* **Audio (Fixed):** Internal speakers, 3.5mm headphone jack, and built-in microphone work properly.
* **Ethernet:** Full Gigabit LAN connectivity (`RealtekRTL8111.kext`).
* **USB Ports:** All USB 3.1 Type-A and USB Type-C ports mapped and functional.
* **Keyboard, Trackpad & Battery:** Multi-touch gestures, brightness/volume hotkeys, and accurate battery percentage readout.
* **Sleep / Wake:** Stable sleep and wake cycles.

### Not Working / Known Limitations
* **Bluetooth (Realtek RTL8821CE):** The built-in Realtek RTL8821CE Bluetooth module is unsupported in macOS and does not work. *(Workaround: Use a supported Broadcom/Intel M.2 replacement card or a macOS-compatible USB Bluetooth dongle).*
* **Apple AirPlay / AirDrop / Continuity:** AirPlay receiver/casting, AirDrop, and Apple Watch Auto Unlock do not work due to missing native Broadcom wireless/Bluetooth hardware protocols.

---

## 🚀 Post-Install & Setup Instructions

> **⚠️ IMPORTANT:** Personal SMBIOS identifiers (`SystemSerialNumber`, `MLB`, `SystemUUID`, and `ROM`) have been stripped from `EFI/OC/config.plist` for privacy. **You must generate your own SMBIOS before booting or signing into Apple ID / iCloud.**

1. **Download the EFI:** Clone this repository or download the latest release ZIP.
2. **Generate SMBIOS:**
   * Open [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) and select **Generate SMBIOS**.
   * Use `MacBookPro16,3` (or the SMBIOS pre-configured in `config.plist`).
3. **Update `config.plist`:**
   * Open `EFI/OC/config.plist` using [ProperTree](https://github.com/corpnewt/ProperTree).
   * Navigate to `PlatformInfo -> Generic` and paste your generated values into:
     * `SystemSerialNumber`
     * `MLB`
     * `SystemUUID`
     * `ROM` (use your Ethernet MAC address without colons)
   * Save the file (`Ctrl + S` / `Cmd + S`).
4. **BIOS Settings:**
   * Disable **Secure Boot**.
   * Set **SATA Controller Mode** to **AHCI**.
   * Enable **AMD SVM** (Virtualization) if needed.
5. **Boot:** Copy the `EFI` folder to your USB installer or internal drive's EFI partition, reboot, and select **Reset NVRAM** on first boot.

---

## 🙏 Credits
* [Acidanthera](https://github.com/acidanthera) for OpenCore, Lilu, VirtualSMC, AppleALC, and essential kexts.
* [ChefKissInc](https://github.com/ChefKissInc) for `NootedRed.kext` (AMD Vega iGPU support).
* [AMD OS X](https://github.com/AMD-OSX/AMD_Vanilla) for AMD Ryzen kernel patches.
* Open-source Realtek `rtw88` / `RTL88WiFi` contributors for RTL8821CE macOS Wi-Fi support.
