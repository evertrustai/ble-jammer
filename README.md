<h1 align="center">
<pre style="color:#00FF7F; font-family: 'Cascadia Code', 'Fira Code', Consolas, monospace; line-height: 1.0;">
██████╗ ██╗     ███████╗         ██╗ █████╗ ███╗   ███╗███╗   ███╗███████╗██████╗ 
██╔══██╗██║     ██╔════╝         ██║██╔══██╗████╗ ████║████╗ ████║██╔════╝██╔══██╗
██████╔╝██║     █████╗           ██║███████║██╔████╔██║██╔████╔██║█████╗  ██████╔╝
██╔══██╗██║     ██╔══╝      ██   ██║██╔══██║██║╚██╔╝██║██║╚██╔╝██║██╔══╝  ██╔══██╗
██████╔╝███████╗███████╗    ╚█████╔╝██║  ██║██║ ╚═╝ ██║██║ ╚═╝ ██║███████╗██║  ██║
╚═════╝ ╚══════╝╚══════╝     ╚════╝ ╚═╝  ╚═╝╚═╝     ╚═╝╚═╝     ╚═╝╚══════╝╚═╝  ╚═╝
</pre>
</h1>

<p align="center">
  <span style="color:#00FF7F;"><b>ESP32 + Dual nRF24L01 2.4 GHz Noise Generator</b></span>
</p>

---

## Overview

This is an **ESP32-based 2.4 GHz noise generator** that drives **two nRF24L01+ modules** as constant-carrier emitters across the ISM band (channels 0–79, i.e. **2.400 – 2.479 GHz**). Because BLE advertising lives on channels 37/38/39 (mapped inside the same 2.4 GHz band) and BLE data channels occupy the rest, saturating the band with carrier energy prevents nearby BLE receivers from successfully demodulating advertising packets or maintaining data connections.

A push button toggles between **two emission modes**:

| Mode | Trigger (GPIO33) | Behavior |
|------|------------------|----------|
| **Mode 1 — Random hopping** | Switch state LOW | Each loop, both radios jump to a random channel in 0–79 with a random microsecond delay. |
| **Mode 2 — Sweep** | Switch state HIGH | Radios step through channels linearly (HP by ±2, SP by ±4) bouncing between channel 2 and 79. |

Both NRFs transmit a **constant RF carrier at max PA** (`RF24_PA_MAX`), 2 Mbps rate, AutoAck/CRC disabled, retries off — maximizing time-on-air per channel.

Before starting, the sketch calls `esp_bt_controller_deinit()`, `esp_wifi_stop()`, `esp_wifi_deinit()`, `esp_wifi_disconnect()` so the ESP32's internal 2.4 GHz radio isn't competing with (or being blocked by) the external nRFs.

---

## Hardware Requirements

- **ESP32** dev board (any ESP32-WROOM / DevKit v1 / NodeMCU-ESP32)
- **2× nRF24L01+** modules (PA+LNA versions recommended for stronger output)
- **1× push button** (toggle / momentary)
- **2× 10 µF electrolytic capacitors** *(strongly recommended across VCC–GND of each nRF24 for stable 3.3 V — nRFs draw transient spikes that brown out ESP32s)*
- Jumper wires, breadboard or PCB
- 5 V / 2 A USB supply (noise generation at PA_MAX is current-hungry)

---

## Pinout

The two nRF24L01 modules sit on the ESP32's two hardware SPI buses: **HSPI** and **VSPI**.

### Radio #1 — HSPI bus (`radio`)

| nRF24L01 Pin | ESP32 GPIO |
|--------------|-----------:|
| SCK          | **14** |
| MISO         | **12** |
| MOSI         | **13** |
| CSN (CS)     | **15** |
| CE           | **16** |
| VCC          | 3.3 V |
| GND          | GND |
| IRQ          | *not connected* |

### Radio #2 — VSPI bus (`radio1`)

| nRF24L01 Pin | ESP32 GPIO |
|--------------|-----------:|
| SCK          | **18** |
| MISO         | **19** |
| MOSI         | **23** |
| CSN (CS)     | **21** |
| CE           | **22** |
| VCC          | 3.3 V |
| GND          | GND |
| IRQ          | *not connected* |

### Mode-Toggle Button

| Component | ESP32 GPIO |
|-----------|-----------:|
| Push button (one leg) | **33** |
| Push button (other leg) | GND |

> `ezButton` handles debouncing (50 ms) internally; the library uses `INPUT_PULLUP` so no external resistor is needed.

---

## Wiring Diagram (text)

```
                    ESP32 DevKit
            ┌──────────────────────────┐
            │                          │
 nRF #1 ────┤ GPIO14 (SCK)             │
 (HSPI) ────┤ GPIO12 (MISO)            │
        ────┤ GPIO13 (MOSI)            │
        ────┤ GPIO15 (CSN)             │
        ────┤ GPIO16 (CE)              │
            │                          │
 nRF #2 ────┤ GPIO18 (SCK)             │
 (VSPI) ────┤ GPIO19 (MISO)            │
        ────┤ GPIO23 (MOSI)            │
        ────┤ GPIO21 (CSN)             │
        ────┤ GPIO22 (CE)              │
            │                          │
 Button ────┤ GPIO33 ──── GND          │
            │                          │
            │ 3.3 V ──→ both nRFs VCC  │
            │ GND   ──→ common ground  │
            └──────────────────────────┘
```

---

## Software / Library Dependencies

Install these from the Arduino IDE **Library Manager**:

| Library | Author | Purpose |
|---------|--------|---------|
| `RF24` | TMRh20 / 2bndy5 | nRF24L01 driver |
| `ezButton` | ArduinoGetStarted | Debounced button handling |
| `SPI` | built-in | HSPI / VSPI buses |
| `esp_bt.h`, `esp_wifi.h` | ESP32 core | De-init BT / Wi-Fi on boot |

ESP32 board support must be installed via the **Boards Manager** (`esp32` by Espressif Systems).

---

## Build & Flash

1. Open `ble-jammer.ino` in Arduino IDE (1.8.19+ or 2.x).
2. Select **Board**: `ESP32 Dev Module` (or your specific ESP32 variant).
3. Set **Upload Speed**: `921600`.
4. Install required libraries (see above).
5. Connect the ESP32 via USB and pick the correct COM port.
6. Click **Upload**.
7. Open Serial Monitor at **115200 baud** — you should see:

   ```
   HP Started !!!
   SP Started !!!
   ```

   followed by `printPrettyDetails()` dumps for each radio.

If a module reports `couldn't start !!!`, check wiring on that SPI bus and the module's **3.3 V supply decoupling cap**.

---

## How the Code Works

### `setup()`
- Disables ESP32's internal Bluetooth + Wi-Fi radios.
- Debounces the toggle switch at 50 ms.
- Calls `initHP()` and `initSP()` — both create a fresh `SPIClass` on HSPI / VSPI, bring up the respective nRF, and start a **constant carrier** on channel 45.

### `one()` — Random mode
```cpp
radio1.setChannel(random(80));
radio.setChannel(random(80));
delayMicroseconds(random(60));
```
Both radios hop randomly across the entire 2.4 GHz band each loop iteration.

### `two()` — Sweep mode
Two counters (`ch` for HP, `ch1` for SP) step up/down with direction flags (`flag`, `flagv`) that flip at the band edges (channel 2 and 79). HP sweeps in steps of **2**, SP in steps of **4**, so the two emitters trace different patterns across the band simultaneously.

### `loop()`
Reads the button state on GPIO 33:
- `HIGH` → `two()` (sweep)
- otherwise → `one()` (random)

---

## File Layout

```
BLE JAMMER/
├── ble-jammer.ino     # Main Arduino sketch
├── ble-jammer.txt     # Original pinout notes
├── LICENSE            # MIT License
└── README.md          # This file
```

---

## Credit

**evertrustai**

---

## ⚠️ Legal & Safety Notice

> **This project is published for educational and academic research purposes only.**
>
> Intentional radio-frequency interference with licensed or unlicensed communications is **illegal in most jurisdictions**, including (but not limited to):
>
> - 🇺🇸 **United States** — 47 U.S.C. § 333 and FCC Part 15 prohibit operation of jamming devices.
> - 🇬🇧 **United Kingdom** — Wireless Telegraphy Act 2006 prohibits interference.
> - 🇪🇺 **European Union** — RED Directive 2014/53/EU and member-state law forbid unauthorized emitters.
> - 🇮🇳 **India** — Indian Wireless Telegraphy Act, 1933 and Indian Telegraph Act, 1885 prohibit use.
>
> **Operate this device only inside a shielded enclosure (Faraday cage / RF chamber) or under an explicit regulatory test license.** Do not transmit where third-party devices, medical equipment, or critical infrastructure could be affected.
>
> The authors and contributors accept no liability for misuse. You are responsible for the laws in your own country.

<p align="center">
  <span style="color:#00FF7F;"><b>— 2.4 GHz RF study build —</b></span>
</p>
