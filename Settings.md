[🇩🇪 Deutsch](Einstellungen) · 🇬🇧 English

# Settings

All settings exist in two places with the same structure:

- **in the editor** in the browser (`http://open-simple-ha.local/` → Settings)
- **on the display** via the gear icon at the top right

They are stored permanently and survive restarts and firmware updates.

## Network

| Setting | Meaning |
|---|---|
| **Home network** | choose your home Wi-Fi and enter the password |
| **Network name** | the display's name on the network – `open-simple-ha` by default, reachable as `open-simple-ha.local` |
| **Web interface (editor)** | access password of the editor; it can be reset on the display |
| **Tailscale** *(beta)* | the display joins your tailnet – editor from anywhere without an open port. Set it up in the editor. |

In operation the display is only on your home network. It opens its own Wi-Fi `open-simple-HA-XXXX` solely for
setup.

## Home Assistant

| Setting | Meaning |
|---|---|
| **Connect to Home Assistant** | connection on/off |
| **Address**, **access token** | see [Connecting Home Assistant](Connecting-Home-Assistant) |
| **Status** | current connection state |
| **Delete token** | disconnects and removes the stored token |
| **Voice assistant** *(beta)* | see [Voice assistant](Voice-assistant) |
| **ESPHome interface** *(beta)* | see [ESPHome interface](ESPHome-interface) |

## MQTT

| Setting | Meaning |
|---|---|
| **MQTT broker** | address, port, user and password of the broker (with Home Assistant: the “Mosquitto broker” add-on) |
| **Base topic** | the display announces its devices under this topic – default `open-simple-ha` |

You only need MQTT if the display's Zigbee devices should appear in Home Assistant or Home Assistant should control
the display (brightness, sound).

## Display

| Setting | Meaning |
|---|---|
| **Brightness** | brightness in operation |
| **Idle mode** | after which time the display rests and what it then shows: *dim*, *black*, *dark clock*, *bouncing logo*, *ball duel* |
| **Time** | set the clock by hand if there is no internet (on the display only) |
| **Top bar** | “Show only the settings icon” hides page tabs, clock and status icons. Tiles and background then reach the very top; you change pages by swiping, dots at the bottom show the page. |

Additionally in the editor: your own logo for the screensaver, background images, custom icons.

## Sound

| Setting | Meaning |
|---|---|
| **Enable sound** | off by default |
| **Music volume**, **alert volume** | adjustable separately |
| **Alert tones** | gong, beep, alarm to try out; stop |

See [Cameras and sound](Cameras-and-sound).

## Zigbee

| Setting | Meaning |
|---|---|
| **Use Zigbee module** | radio module on/off |
| **Pair device** | opens the network for 3 minutes |
| **Radio** | channel, transmit power, poll measurements, measure channels, check reception |
| **Devices** | values, settings, name, remove |
| **Messages of the module** | log of the radio module |
| **Re-form network** | on the display only – all devices have to be paired again afterwards |

See [Zigbee devices](Zigbee-devices) and [Zigbee radio and troubleshooting](Zigbee-radio-and-troubleshooting).

## Backup

Saves layout, names, settings, logo and backgrounds to the **microSD card** and restores them from there.

- Wi-Fi and MQTT passwords are stored in the backup **in readable form**. Keep the card accordingly.
- The **Home Assistant access token is not included** and has to be entered again after restoring.

## Info

- firmware version, IP address, Wi-Fi signal, free memory, uptime
- **Firmware update** (in the editor): choose the file from `release/ota/`
- **Radio chip (ESP32-C6)**: the display's Wi-Fi chip; the display checks its firmware by itself
- **Troubleshooting (debug log)**: off by default – see [Diagnostics](Diagnostics)

## Back to factory settings

Flash “Complete (set up from scratch)” in the web flasher – that erases all settings. See [Installing](Installing).
