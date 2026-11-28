[🇩🇪 Deutsch](Überblick) · 🇬🇧 English

# Overview

open-simple-HA is firmware for a 7-inch touch display that hangs on the wall and operates your Home Assistant. You
build the pages with their tiles in the browser – the display serves the editor itself.

## What it does

| Area | Features |
|---|---|
| **Tiles** | lights and switches with dimming and colour; sensors, climate, covers, locks, media players, scenes, scripts and more *(beta)*; “icon only” tile |
| **Pages** | up to eight pages, a background image per page, swipe to change |
| **Cameras** *(beta)* | preview in the tile, full screen on tap |
| **Zigbee** | pair devices directly with the display; they appear in Home Assistant automatically |
| **Voice** *(beta)* | voice assistant with the display's microphone, wake word on the device or from Home Assistant |
| **Sound** *(beta)* | alert tones, MP3 from the SD card, media player for music and announcements |
| **Editor** | in the browser, also on a phone; live view of the display; Home Assistant icon catalogue |
| **Other** | idle mode with screensaver, backup to SD card, update through the web UI, Tailscale *(beta)* |

## How it talks to Home Assistant

The display needs **no custom integration** and no HACS. It uses three separate routes that you can enable
individually:

| Route | Used for | What you need |
|---|---|---|
| **WebSocket API with access token** | showing and controlling Home Assistant devices as tiles, cameras, voice assistant | a long-lived access token |
| **MQTT** | reporting the display's Zigbee devices to Home Assistant; display brightness, sound, volume as devices | the “Mosquitto broker” add-on |
| **ESPHome interface** *(beta)* | media player, voice satellite | nothing – Home Assistant discovers the display |

The first route is enough to get started.

## What you need

- **Display:** Elecrow CrowPanel Advanced 7" (ESP32-P4), board V1.2, 1024 × 600
- **Zigbee** (optional): Elecrow's ESP32-H2 radio module for the display's module slot, with the antenna attached
- **Home Assistant** on the same network
- **Speaker** (optional, 4–8 Ω) for tones and spoken replies
- **microSD card** (optional) for backups, your own sounds and the debug log
- For flashing: a PC with Chrome or Edge and a USB-C data cable

> Only the 7" panel in revision V1.2 has been tested so far. Elecrow's 9" and 10.1" variants are untested.

## Status

Running on the real device: boot, Wi-Fi, tiles from Home Assistant, camera tiles, a Zigbee plug and a button (fast
switching too), Zigbee devices in Home Assistant, channel change, speech recognition through the microphone.

Everything marked *(beta)* is built in but not yet, or only briefly, tested. The exact state is in the
[CHANGELOG](https://github.com/cyclemat/open-simple-ha-display/blob/main/CHANGELOG.md) (German).

## Where it comes from

The display grew out of the camper project [Simple Open Camper](https://github.com/cyclemat/simple-open-camper),
where the same panel runs a caravan without any Home Assistant. open-simple-HA takes the same user interface and the
same editor – but only for Home Assistant.

**Next:** [Installing](Installing)
