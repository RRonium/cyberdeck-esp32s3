# Cyberdeck · ESP32-S3

*Sannidhya Biswas & Jyotiraditya Kansal*

A handheld, open-source security auditing device built on a single ESP32-S3. It inspects five wireless and physical interfaces (Wi-Fi, Bluetooth LE, 2.4 GHz nRF24, infrared and 13.56 MHz RFID) and runs either standalone from its own touchscreen or from a browser dashboard over USB.

<p align="center">
  <img src="docs/images/photos/deck-spectrum-scan.jpg" alt="The cyberdeck touchscreen showing a live 2.4 GHz spectrum scan" width="55%">
</p>

## Problem

Auditing the radios and short-range interfaces around us usually takes several separate tools, each with its own software, and most of them need a laptop. That makes field work slow and the kit expensive and hard to learn.

## Solution

One low-cost board that covers all five interfaces, fits in a hand and works without a computer. The same firmware also streams every reading to a browser, so results can be logged and studied in detail.

## How it works

- **Hardware:** ESP32-S3 (N16R8), 2.8" ILI9341 touchscreen with XPT2046 touch, nRF24L01+ radio, 38 kHz IR receiver and transmitter, RC522 RFID reader. The display, touch and radio share one SPI bus.
- **Firmware:** a single Arduino sketch with a touch menu, live charts and a reference page for every module. A custom touch driver with saved calibration replaces the stock libraries, which failed on this board.
- **Dashboard:** a static web app using the Web Serial API ([live here](https://rronium.github.io/cyberdeck-esp32s3/)). It exchanges newline-delimited JSON with the board at 115200 baud, needs no install and sends nothing to a server.

## Results

- **30 modules across 5 subsystems**, all tested on hardware:
  - Wi-Fi: scan, wardriving, promiscuous capture, network discovery, AP hosting, frame lab
  - BLE: scan, GATT services, advertisement capture, beacons, GATT explorer, device testing
  - nRF24: spectrum scan, packet sniffer, address discovery, protocol analysis, packet storage, lab transmitter
  - Infrared: 38 kHz carrier, pulse learning, replay, protocol decode, signal analysis, LED test
  - RFID: card fingerprint, memory dump, default-key audit, magic-card clone, NDEF read/write, reader monitor
- Wi-Fi, BLE, nRF24 and IR run fully on the device; RFID currently runs through the USB firmware.
- Touchscreen and browser stay in sync and can control the same session.

<table>
  <tr>
    <td width="50%"><img src="docs/images/photos/deck-setup.jpg" alt="The prototype: ESP32-S3, nRF24 radio with antenna and touchscreen"></td>
    <td width="50%"><img src="docs/images/photos/deck-address-discovery-2.jpg" alt="nRF24 address discovery on the touchscreen"></td>
  </tr>
  <tr>
    <td><img src="docs/images/photos/deck-spectrum-scan-2.jpg" alt="Spectrum scan close-up"></td>
    <td><img src="docs/images/photos/deck-address-discovery.jpg" alt="Handheld address discovery view"></td>
  </tr>
</table>

## Getting started

1. Install **Adafruit ILI9341**, **ArduinoJson** v7, **RF24** and **IRremoteESP8266** in the Arduino IDE (add **MFRC522** for the USB build).
2. Flash `firmware/00_integrated_cyberdeck_firmware/` with board **ESP32S3 Dev Module**, Flash **16MB**, PSRAM **OPI**, **USB CDC On Boot: Enabled**, partition **16M Flash (3MB APP)**. For RFID, flash `firmware/unified_firmware/` instead.
3. Calibrate touch on first boot, then pick a module on screen, or open the [dashboard](https://rronium.github.io/cyberdeck-esp32s3/) in Chrome or Edge and connect over USB.

## Roadmap

mk1 finishes by moving RFID onto the device. mk2 adds a Raspberry Pi for on-device machine learning and cross-band sensor fusion.

---

<sub>For education and authorized testing only. Audit only networks and devices you own or have permission to test.</sub>
