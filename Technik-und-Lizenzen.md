🇩🇪 Deutsch · [🇬🇧 English](Technical-background-and-licences)

# Technik und Lizenzen

## Hardware

| Baustein | Aufgabe |
|---|---|
| **ESP32-P4** | Hauptprozessor: Oberfläche, Webserver, Verbindung zu Home Assistant, Ton, Sprache |
| **ESP32-C6** | WLAN-Chip des Displays |
| **ESP32-H2** (Steckmodul) | Zigbee-Koordinator mit eigener Firmware |
| Display | 7 Zoll, 1024 × 600, kapazitiver Touch |
| Mikrofon | PDM-Mikrofon auf der Platine |
| Ton | Lautsprecher-Buchse, 4–8 Ω |
| Speicher | 16 MB Flash, PSRAM, microSD-Steckplatz |

## Aufbau der Firmware

```
                 ┌──────────────────────── Home Assistant ────────────────────────┐
                 │  WebSocket-API        MQTT-Broker         ESPHome-Integration  │
                 └───────▲───────────────────▲──────────────────────▲─────────────┘
        Kacheln, Kameras │     Zigbee-Geräte │   Media Player,      │
        Sprachassistent  │     Display, Ton  │   Sprach-Satellit    │
                 ┌───────┴───────────────────┴──────────────────────┴─────────────┐
                 │                    Display (ESP32-P4)                          │
                 │  Oberfläche (LVGL) · Webserver + Editor · Ton · Sprache        │
                 └───────────────────────────────▲────────────────────────────────┘
                                                 │ serielle Leitung
                                     ┌───────────┴───────────┐
                                     │ Zigbee-Modul (ESP32-H2)│── Funk ── Zigbee-Geräte
                                     └───────────────────────┘
```

- Die **Oberfläche** ist mit LVGL 8.4 gebaut.
- Der **Editor** ist eine einzelne Webseite, die das Display ausliefert. Die Geräteliste von Home Assistant reicht
  das Display nur an den Browser durch; im Display selbst bleibt sie nicht gespeichert.
- Das **Zigbee-Modul** ist ein eigenständiger Koordinator. Es spricht mit dem Display über eine serielle Leitung in
  JSON-Zeilen und bringt die Gerätedatenbank von Zigbee2MQTT mit.

## Grundsätze

- **Arbeitsspeicher sparsam:** Puffer werden bei Bedarf angelegt und wieder freigegeben, große Puffer liegen im PSRAM.
- **Module ab Werk aus:** Sprachassistent, ESPHome-Schnittstelle, Ton und Tailscale starten nur, wenn du sie
  einschaltest und einrichtest.
- **Diagnose nur auf Anfrage:** kein Dauer-Log.
- **Kein Daten-Kreislauf:** Was das Display an Home Assistant meldet, holt es nie von dort zurück.

## Kein Daten-Kreislauf im Detail

Das Display gibt seine Zigbee-Geräte über MQTT an Home Assistant und holt sich Geräte über die WebSocket-API. Ohne
Schutz würde ein Zigbee-Gerät so über Home Assistant wieder im Display landen.

- Über MQTT meldet das Display ausschließlich Geräte seines eigenen Zigbee-Moduls und sich selbst.
- Jede gemeldete Entität trägt ein Attribut mit der Kennung des Displays. Daran erkennt es seine eigenen Geräte und
  bietet sie in der Geräteliste nicht an.
- Liegt so ein Gerät trotzdem als Home-Assistant-Kachel im Layout, schaltet das Display es nicht über Home Assistant.
- Unter `homeassistant/` liest das Display nur den Status von Home Assistant (für das erneute Melden nach einem
  Neustart) und seine eigenen Einträge (zum Aufräumen entfernter Geräte).
- Feste Kennungen je Gerät und Wert verhindern Doppelte.

## Verwendete Bibliotheken, Schriften und Symbole

| Bestandteil | Quelle | Lizenz |
|---|---|---|
| LVGL 8.4 | [lvgl/lvgl](https://github.com/lvgl/lvgl) | MIT |
| ArduinoJson | [bblanchon/ArduinoJson](https://github.com/bblanchon/ArduinoJson) | MIT |
| Arduino-ESP32 / ESP-IDF | [espressif](https://github.com/espressif/arduino-esp32) | Apache-2.0 |
| Zigbee-Stack (esp-zigbee-lib, ZBOSS) | [espressif/esp-zigbee-sdk](https://github.com/espressif/esp-zigbee-sdk) | Apache-2.0 / Espressif |
| WakeNet (Aufweckwörter) | [espressif/esp-sr](https://github.com/espressif/esp-sr) | Espressif MIT (nur für Espressif-Chips) |
| microlink, WireGuard für lwIP (Tailscale) | `src/third_party/microlink` | MIT / BSD |
| minimp3 | [lieff/minimp3](https://github.com/lieff/minimp3) | CC0 |
| Inter (Schrift) | [rsms/inter](https://github.com/rsms/inter) | SIL OFL 1.1 |
| Phosphor Icons (eingebaute Symbole) | [phosphor-icons](https://github.com/phosphor-icons/core) | MIT |
| Material Design Icons (nur auf Wunsch nachgeladen) | [Pictogrammers](https://pictogrammers.com/library/mdi/) | Apache-2.0 |
| Gerätedatenbank des Zigbee-Moduls | [zigbee-herdsman-converters](https://github.com/Koenkk/zigbee-herdsman-converters) | MIT |

**Nur Protokollwissen, eigener Code:**
- Die Namen der Zigbee-Werte folgen [Zigbee2MQTT](https://www.zigbee2mqtt.io/).
- Die ESPHome-Schnittstelle folgt der Protokollbeschreibung aus
  [aioesphomeapi](https://github.com/esphome/aioesphomeapi) (MIT). Sie enthält keinen Code aus ESPHome.

## Lizenz des Projekts

**[PolyForm Noncommercial 1.0.0](https://github.com/cyclemat/open-simple-ha-display/blob/main/LICENSE)** –
Copyright © 2026 cyclemat.

- ✅ **Erlaubt:** privat nutzen, ändern, weitergeben – ohne kommerziellen Zweck.
- ❌ **Nicht erlaubt ohne gesonderte Lizenz:** die Firmware oder Geräte mit dieser Firmware verkaufen, gewerblich
  einbauen oder als Dienstleistung anbieten.
- Teile in `src/third_party/` stehen unter eigenen, freizügigen Lizenzen.

## Markenhinweis

Privates Hobbyprojekt. Nicht verbunden mit Home Assistant (Open Home Foundation), Elecrow, Espressif, ESPHome,
Tailscale oder Zigbee2MQTT. Die genannten Namen sind Marken ihrer Inhaber und dienen nur der Beschreibung.
