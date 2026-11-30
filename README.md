# Hospital Item Tracking Prototype

NFC equipment tracking for hospitals. Class project at Western University, Jan to May 2026, built by a 6-person team led by Elliot Chia.

## What it does
Hospitals lose time looking for mobile equipment like infusion pumps and vital sign monitors. This prototype tracks that equipment in two ways:

- **NFC check-in:** an ESP32-C3 with an NFC reader scans an item's tag and registers it on a live web dashboard.
- **Simulated long-range (UHF) tracking:** real long-range tracking hardware was out of the course's budget and time, so a simulated UHF mode shows items moving between zones on a floorplan. This mode was built with ChatGPT.

The dashboard updates in real time for everyone who has it open.

## How it fits together

```text
ESP32-C3 + NFC reader (firmware/esp32_nfc_reader.ino)
        │  USB serial, 115200 baud
        ▼
backend/hardware.py   reads tag IDs from serial on a background thread
        │
        ▼
backend/app.py        Flask + Flask-SocketIO: REST API, pushes updates to browsers
backend/store.py      saves state to hospital_tracker_data.json
        │
        ▼
frontend/             dashboard: item registration, inventory, UHF floorplan simulation
```

## Hardware note
The final build used a PN532 NFC module. The firmware file in this repo is written for an MFRC522 reader (`MFRC522` library over SPI).
