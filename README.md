# ExtIO-RTL2832-Plugin
ExtIO plugin (ExtIO_RTL2832.dll) for RTL-SDR dongles. Enables hardware control, frequency tuning, and signal decoding for SDR software like HDSDR and Winrad.
# ExtIO_RTL2832 Plugin for RTL-SDR 📻

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![Platform: Windows](https://img.shields.io/badge/Platform-Windows-lightgrey.svg)
![Hardware: RTL-SDR](https://img.shields.io/badge/Hardware-RTL--SDR-green.svg)

## Overview
This repository provides the `ExtIO_RTL2832.dll` file, an essential External I/O (ExtIO) plugin for RTL-SDR dongles (including the RTL-SDR V3). This DLL acts as the primary interface bridge between RTL2832U-based hardware and SDR software, enabling full hardware control for signal tracking and data decoding.

## 🚀 Features
* **Hardware Recognition:** Allows SDR software (like HDSDR, Winrad, Studio1) to recognize and communicate with RTL-SDR USB dongles.
* **Frequency Tuning:** Direct control over tuning frequencies for various applications (FM, ADS-B, Satellite tracking, etc.).
* **Gain Control:** Supports Manual RF Gain adjustments and Automatic Gain Control (AGC) for optimal signal reception.
* **Sample Rate Adjustment:** Control the bandwidth/sample rate (e.g., 2.048 MSPS, 2.4 MSPS) directly from the software interface.
* **PPM Correction:** Allows for frequency offset adjustment (PPM correction) to compensate for crystal oscillator inaccuracies.
* **Offset Tuning:** Helps to eliminate the DC spike in the center of the spectrum.

## 💻 Compatibility
This plugin is designed to work with Windows-based SDR software that supports the ExtIO standard.
* **Tested Software:** HDSDR, Winrad, Studio1, SDR# (with ExtIO wrapper).
* **Hardware:** Any generic RTL2832U based RTL-SDR dongle.

## 🛠️ Installation & Usage
1. Download the `ExtIO_RTL2832.dll` file from this repository.
2. Locate the installation folder of your preferred SDR software (e.g., `C:\Program Files (x86)\HDSDR`).
3. Copy and paste the `ExtIO_RTL2832.dll` file into that main directory.
4. Launch your SDR software.
5. In the software settings or prompt, select `ExtIO_RTL2832.dll` as your input device/source.
6. Connect your RTL-SDR dongle, click "Start," and begin exploring the RF spectrum!

## ⚠️ Requirements
Ensure you have installed the correct WinUSB drivers for your RTL-SDR dongle using [Zadig](https://zadig.akeo.ie/) before using this plugin.

## 👨‍💻 Author
**Thejanu Dileepa** Feel free to open an issue if you encounter any bugs or have questions regarding the setup.

## 📄 License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
