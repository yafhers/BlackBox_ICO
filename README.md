<div align="center">

<img src="docs/banner.svg?v=1" alt="BlackBox - Secure laboratory measurement recorder" width="100%">

![MCU](https://img.shields.io/badge/ESP32--S3-c4102f?style=for-the-badge)
![Network](https://img.shields.io/badge/Ethernet_+_Wi--Fi-9f0d26?style=for-the-badge)
![Security](https://img.shields.io/badge/Secure_element-7a0a1d?style=for-the-badge)
![Cloud](https://img.shields.io/badge/AWS-5c0816?style=for-the-badge)
![Altium](https://img.shields.io/badge/Altium_Designer-3d0510?style=for-the-badge)

</div>

---

<img src="docs/assets/h-overview.svg?v=1" alt="Overview" width="100%">

**BlackBox** is an electronic device that records the measurements of laboratory instruments (balances, pH meters, thermometers and similar) by itself, identifies each sample and sends the result to a central database. It was designed and built by me for **ICO (International Certification Organization)**.

In many laboratories, measurements are still written down by hand. That opens the door to transcription mistakes, lost records and falsified values. BlackBox removes the person from that step: it reads the value directly from the instrument, links it to the sample and stores it securely.

- **Automatic capture** from the instrument over RS-232, RS-485 or TCP. A value is saved when it is stable, not every time it changes.
- **Sample identification** with barcode or RFID, so every measurement belongs to a known sample.
- **Central database in AWS**, where all the measurements end up.
- **Hardware and software protection:** a secure element that identifies the device and cannot be copied, a lid sensor that reports when the case is opened, and an encrypted link to the server.
- **No lost data:** measurements stay in the device memory until the server confirms receipt, even if the network or the power goes down. A backup battery keeps the device running.
- **Simple installation** with a Windows app that checks the device, configures it and runs a final test.

<img src="docs/assets/h-how.svg?v=1" alt="How it works" width="100%">

<img src="docs/assets/architecture.svg?v=1" alt="BlackBox architecture: from the instrument to the cloud" width="100%">

The instrument sends its readings to the board through a serial or network connection. The sample is identified with a barcode or an RFID tag. An ESP32-S3 combines both, timestamps the measurement with a real-time clock and relies on a secure element for the device identity. The result is sent over Ethernet or Wi-Fi to the database in AWS. If the server cannot be reached, the measurement is kept in the device and sent later. The firmware can be updated over the air with a rollback mechanism, so a failed update does not leave the device unusable.

<img src="docs/assets/h-specs.svg?v=1" alt="Key figures" width="100%">

| Block | Implementation |
|---|---|
| Microcontroller | ESP32-S3-WROOM-1, 16 MB flash, 8 MB PSRAM |
| Network | Ethernet (W5500, SPI) and Wi-Fi |
| Device security | ATECC608B secure element, lid (tamper) sensor, encrypted link (TLS) |
| Instrument interfaces | RS-232, RS-485 (selectable 120 Ω termination), network (TCP) |
| Sample identification | Barcode reader, RFID module connector |
| Time | Real-time clock with coin-cell backup |
| Power | 12 to 24 V adapter, Li-ion backup battery with charger |
| User interface | OLED display, status LED, button, buzzer |
| Connections | USB-C (programming and setup), USB host |
| Firmware | ESP-IDF, dual-partition OTA updates with rollback |
| Design tool | Altium Designer, 10 schematic sheets |

<img src="docs/assets/h-hardware.svg?v=1" alt="Hardware" width="100%">

<p align="center">
  <img src="docs/photos/board-top.jpg?v=1" alt="BlackBox board, top view" width="60%">
</p>

<p align="center">
  <img src="docs/photos/boards-pair.jpg?v=1" alt="Two BlackBox boards powered on" width="100%">
</p>

<p align="center">
  <img src="docs/photos/board-oled.jpg?v=1" alt="Board with the OLED display connected" width="49%">
  <img src="docs/photos/board-battery.jpg?v=1" alt="Board running from a Li-ion battery" width="49%">
</p>

<p align="center">
  <img src="docs/design/render-3d.jpg?v=1" alt="3D render of the board" width="49%">
  <img src="docs/design/render-top.jpg?v=1" alt="Top view render of the board" width="49%">
</p>

<img src="docs/assets/h-enclosure.svg?v=1" alt="Enclosure" width="100%">

The board is installed in a 3D-printed case with the OLED display, a button, the power switch and openings for the serial and network connectors. It has been built in black and in translucent versions.

<p align="center">
  <img src="docs/photos/cases-pair.jpg?v=1" alt="Black and translucent cases with the display on" width="49%">
  <img src="docs/photos/case-open.jpg?v=1" alt="Open case with the board inside" width="49%">
</p>

<p align="center">
  <img src="docs/photos/case-translucent.jpg?v=1" alt="Translucent case" width="32%">
</p>

<img src="docs/assets/h-hmi.svg?v=1" alt="Setup app" width="100%">

A Windows application guides the technician through the installation in five steps: checking the device (clock, backup battery, power, lid sensor, security chip and barcode reader), registering the customer and the instrument, configuring the network, configuring the instrument connection, and a final test that confirms a complete measurement reaches the server. The interface is in Spanish.

<p align="center">
  <img src="docs/hmi/hmi-1-login.jpg?v=1" alt="Login screen" width="49%">
  <img src="docs/hmi/hmi-2-equipo.jpg?v=1" alt="Step 1, device check" width="49%">
</p>

<p align="center">
  <img src="docs/hmi/hmi-3-registro.jpg?v=1" alt="Step 2, customer and instrument registration" width="49%">
  <img src="docs/hmi/hmi-4-red.jpg?v=1" alt="Step 3, network configuration" width="49%">
</p>

<p align="center">
  <img src="docs/hmi/hmi-5-instrumento.jpg?v=1" alt="Step 4, instrument connection" width="49%">
  <img src="docs/hmi/hmi-6-verificacion.jpg?v=1" alt="Step 5, final test" width="49%">
</p>

<img src="docs/assets/h-evolution.svg?v=1" alt="Design evolution" width="100%">

BlackBox went through several iterations before the final board. The first ones were built around off-the-shelf modules, and later versions moved to custom boards with the ESP32 module soldered on, ending in the current design.

<p align="center">
  <img src="docs/photos/versions.jpg?v=1" alt="Earlier versions of the board" width="80%">
</p>

<img src="docs/assets/h-making.svg?v=1" alt="Behind the scenes" width="100%">

<p align="center">
  <img src="docs/photos/design-desk.jpg?v=1" alt="Design workstation with the PCB project open" width="100%">
</p>

<p align="center">
  <img src="docs/design/fab-preview.jpg?v=1" alt="Assembly preview before manufacturing" width="49%">
  <img src="docs/photos/workbench.jpg?v=1" alt="Assembly of the first units on the workbench" width="30%">
</p>

<img src="docs/assets/h-structure.svg?v=1" alt="Repository structure" width="100%">

```
docs/
  banner.svg      Banner
  assets/         Section headers and diagram
  design/         Renders and manufacturing preview
  hmi/            Screens of the setup app
  photos/         Boards, enclosures, versions and workbench
```

The Altium projects, firmware and application source code, Gerber files, bill of materials, certificates and keys are not published.

<img src="docs/assets/h-credits.svg?v=1" alt="Credits" width="100%">

Designed and built by **Yafhers Mendoza** for **ICO (International Certification Organization)**. The ICO name and logo belong to ICO.

**License:** all rights reserved.

---

<div align="center">

Made by <a href="https://github.com/yafhers"><b>Yafhers Mendoza</b></a> · Electronic Engineer · FPGA · PCB Design · Embedded Systems

</div>
