[🇩🇪 Deutsch](ESPHome-Schnittstelle) · 🇬🇧 English

# ESPHome interface *(beta)*

In addition to the access token and MQTT, the display can announce itself to Home Assistant as an **ESPHome device**.
That brings two things the other routes cannot do:

- a **media player** – music, radio and spoken announcements from Home Assistant through the display's speaker
- a **voice satellite** – the voice assistant then runs over this interface

## Switching it on

1. **Settings → Home Assistant → ESPHome interface** → “Appear in Home Assistant as an ESPHome device”.
2. In Home Assistant under *Settings → Devices & services* the display shows up as **“Discovered”** under ESPHome.
   Click **Configure** and confirm.
3. If it is not found automatically: add the **ESPHome** integration, use the display's IP address as host, port
   **6053**. No key is requested.

The interface is **off by default**.

## Media player

After setup Home Assistant has a media player named after the display. It accepts:

- **music and streams** (MP3) – through the media browser or the `media_player.play_media` action
- **announcements** – e.g. text-to-speech via `tts.speak` with the display as the target

Requirement: a speaker on the display. Sound switches itself on for this.

## Voice satellite

In the [voice assistant](Voice-assistant) settings set the **route to Home Assistant** to “As ESPHome voice
satellite”. Then:

- the display appears in Home Assistant as a voice satellite and can be assigned to a pipeline,
- you can change the **wake word** from Home Assistant as well,
- **announcements** and “start conversation” from Home Assistant work.

## What stays in place alongside

The ESPHome interface replaces nothing:

| Route | remains responsible for |
|---|---|
| access token | tiles, cameras |
| MQTT | Zigbee devices, display brightness, sound notification |
| ESPHome | media player, voice satellite |

## Security

The connection is **unencrypted** (no Noise key). Anyone on your home network can connect to the interface. Only
switch it on in a network you trust.

## Status

| Function | Status |
|---|---|
| Home Assistant discovers the display and connects | seen on the device (Home Assistant 2026.11) |
| media player | not yet tested |
| voice satellite, announcements | not yet tested |

## Is this ESPHome?

No. The display does **not run ESPHome**. The interface is an independent implementation of the protocol based on
the description in [aioesphomeapi](https://github.com/esphome/aioesphomeapi) (MIT licence). It contains no ESPHome
code. That is also why you cannot modify the display with an ESPHome YAML file or update it from the ESPHome
dashboard.
