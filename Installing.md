[🇩🇪 Deutsch](Installation) · 🇬🇧 English

# Installing

The firmware goes onto the display over USB – most easily with the web flasher, no toolchain needed.

## Web flasher

1. Open the flasher: **[cyclemat.github.io/open-simple-ha-display/flasher](https://cyclemat.github.io/open-simple-ha-display/flasher/)**
   – nothing to download, nothing to install.
2. It needs **Chrome or Edge on a PC** – Firefox and Safari cannot flash over USB.
3. In the “open-simple-HA Display” card pick the **firmware language**: Deutsch or English.
4. Connect the display to the PC with a **USB-C data cable** (the display's port, not the Zigbee module's).
5. Press the matching button, choose the serial port in the browser dialog and wait for “Installation complete”. The
   display then restarts.

| Button | When | Effect |
|---|---|---|
| **Firmware only (update)** | device already set up | settings, Wi-Fi, tiles and token are kept |
| **Complete (set up from scratch)** | new device | sets everything up anew – **erases all settings** |

**Stuck at “Connecting …”?** Hold **BOOT** on the display, tap **RESET**, release BOOT. Then try again.

### Without internet

[Download the repository](https://github.com/cyclemat/open-simple-ha-display/archive/refs/heads/main.zip), unpack it
and double-click **`flasher.bat`**. The same flasher then opens locally at `http://localhost:8766/flasher/`.

## Zigbee module

The ESP32-H2 radio module has its own firmware and its own card in the flasher *(beta)*.

- Flash it through the **module's own USB-C port**, not the display's.
- Order: **module first, then the display.**
- “Firmware only (update)” keeps the Zigbee network and all paired devices.
- “Complete” with “Erase device” removes the Zigbee network – all devices have to be paired again.

## The files in the `release/` folder

| File | Content | Address |
|---|---|---|
| `open-simple-ha-display.bin` | display, complete image, **German** | `0x0` |
| `open-simple-ha-display-en.bin` | display, complete image, **English** | `0x0` |
| `ota/open-simple-ha-display.bin` | firmware only, German – for updating | `0x10000` |
| `ota/open-simple-ha-display-en.bin` | firmware only, English | `0x10000` |
| `zigbee-modul-h2.bin` | Zigbee module, complete (firmware + device drivers) | `0x0` |
| `ota/zigbee-modul-h2.bin` | Zigbee module, firmware only | `0x10000` |
| `zb_drivers.bin` | device drivers of the Zigbee module | `0x1F0000` |

## Updating without a cable

A display that is already set up can be updated through the web UI:

1. Open the editor (`http://open-simple-ha.local/`).
2. **Settings → Info → choose the firmware file** – the file from `release/ota/`.
3. Wait until the display restarts. All settings are kept.

The Zigbee module can only be updated over USB.

## Build it yourself

You need [PlatformIO](https://platformio.org/) with
[pioarduino](https://github.com/pioarduino/platform-espressif32).

```
pio run -t upload                       # display, German (environment ha-display-p4)
pio run -e ha-display-p4-en -t upload   # display, English
pio run -d h2 -t upload                 # Zigbee module, through its own USB-C port
```

Afterwards `python tools/make_release.py` copies the built files to `release/` and writes the flasher manifests.

**Next:** [First steps](First-steps)
