[🇩🇪 Deutsch](Technik-und-Lizenzen) · 🇬🇧 English

# Technical background and licences

## Hardware

| Part | Role |
|---|---|
| **ESP32-P4** | main processor: user interface, web server, connection to Home Assistant, sound, voice |
| **ESP32-C6** | the display's Wi-Fi chip |
| **ESP32-H2** (plug-in module) | Zigbee coordinator with its own firmware |
| Display | 7 inch, 1024 × 600, capacitive touch |
| Microphone | PDM microphone on the board |
| Sound | speaker socket, 4–8 Ω |
| Storage | 16 MB flash, PSRAM, microSD slot |

## Structure of the firmware

```
                 ┌──────────────────────── Home Assistant ────────────────────────┐
                 │  WebSocket API        MQTT broker         ESPHome integration  │
                 └───────▲───────────────────▲──────────────────────▲─────────────┘
        tiles, cameras   │    Zigbee devices │   media player,      │
        voice assistant  │    display, sound │   voice satellite    │
                 ┌───────┴───────────────────┴──────────────────────┴─────────────┐
                 │                    Display (ESP32-P4)                          │
                 │  UI (LVGL) · web server + editor · sound · voice               │
                 └───────────────────────────────▲────────────────────────────────┘
                                                 │ serial link
                                     ┌───────────┴───────────┐
                                     │ Zigbee module (ESP32-H2)│── radio ── Zigbee devices
                                     └───────────────────────┘
```

- The **user interface** is built with LVGL 8.4.
- The **editor** is a single web page served by the display. The display only passes Home Assistant's device list on
  to the browser; it is not stored in the display itself.
- The **Zigbee module** is a self-contained coordinator. It talks to the display over a serial link in JSON lines and
  ships with Zigbee2MQTT's device database.

## Principles

- **Frugal with memory:** buffers are allocated on demand and freed again, large buffers live in PSRAM.
- **Modules off by default:** voice assistant, ESPHome interface, sound and Tailscale only start when you switch
  them on and set them up.
- **Diagnostics on request only:** no permanent log.
- **No data loop:** what the display reports to Home Assistant it never fetches back from there.

## The data loop protection in detail

The display hands its Zigbee devices to Home Assistant via MQTT and fetches devices through the WebSocket API.
Without protection a Zigbee device would come back into the display through Home Assistant.

- Via MQTT the display reports exclusively the devices of its own Zigbee module, and itself.
- Every reported entity carries an attribute with the display's identifier. That is how it recognises its own
  devices and leaves them out of the device list.
- If such a device nevertheless sits in the layout as a Home Assistant tile, the display does not switch it through
  Home Assistant.
- Under `homeassistant/` the display only reads Home Assistant's status (to announce everything again after a
  restart) and its own entries (to clean up removed devices).
- Fixed identifiers per device and value prevent duplicates.

## Libraries, fonts and icons

| Part | Source | Licence |
|---|---|---|
| LVGL 8.4 | [lvgl/lvgl](https://github.com/lvgl/lvgl) | MIT |
| ArduinoJson | [bblanchon/ArduinoJson](https://github.com/bblanchon/ArduinoJson) | MIT |
| Arduino-ESP32 / ESP-IDF | [espressif](https://github.com/espressif/arduino-esp32) | Apache-2.0 |
| Zigbee stack (esp-zigbee-lib, ZBOSS) | [espressif/esp-zigbee-sdk](https://github.com/espressif/esp-zigbee-sdk) | Apache-2.0 / Espressif |
| WakeNet (wake words) | [espressif/esp-sr](https://github.com/espressif/esp-sr) | Espressif MIT (Espressif chips only) |
| microlink, WireGuard for lwIP (Tailscale) | `src/third_party/microlink` | MIT / BSD |
| minimp3 | [lieff/minimp3](https://github.com/lieff/minimp3) | CC0 |
| Inter (font) | [rsms/inter](https://github.com/rsms/inter) | SIL OFL 1.1 |
| Phosphor Icons (built-in icons) | [phosphor-icons](https://github.com/phosphor-icons/core) | MIT |
| Material Design Icons (loaded on request only) | [Pictogrammers](https://pictogrammers.com/library/mdi/) | Apache-2.0 |
| Device database of the Zigbee module | [zigbee-herdsman-converters](https://github.com/Koenkk/zigbee-herdsman-converters) | MIT |

**Protocol knowledge only, own code:**
- The names of Zigbee values follow [Zigbee2MQTT](https://www.zigbee2mqtt.io/).
- The ESPHome interface follows the protocol description in
  [aioesphomeapi](https://github.com/esphome/aioesphomeapi) (MIT). It contains no ESPHome code.

## Project licence

**[PolyForm Noncommercial 1.0.0](https://github.com/cyclemat/open-simple-ha-display/blob/main/LICENSE)** –
Copyright © 2026 cyclemat.

- ✅ **Allowed:** private use, modification and sharing – without a commercial purpose.
- ❌ **Not allowed without a separate licence:** selling the firmware or devices running it, commercial installation,
  or offering it as a service.
- Parts in `src/third_party/` are under their own permissive licences.

## Trademark notice

Private hobby project. Not affiliated with Home Assistant (Open Home Foundation), Elecrow, Espressif, ESPHome,
Tailscale or Zigbee2MQTT. The names mentioned are trademarks of their owners and are used for description only.
