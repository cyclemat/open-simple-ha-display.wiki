[🇩🇪 Deutsch](Diagnose) · 🇬🇧 English

# Diagnostics

The display writes **no permanent log**. Diagnostics only run when you ask for them – through the serial console or
the debug log.

## Serial console

Connect the display to the PC via USB-C and open a terminal at **115200 baud** (e.g. PlatformIO's serial monitor or
PuTTY). Type a command, press Enter. The console answers in German.

> Keep **DTR and RTS switched off** when opening the port – otherwise the display restarts.

### General

| Command | Effect |
|---|---|
| `help` | lists all commands |
| `debug` | overview: firmware, network, memory, connections |
| `tasks` | running tasks and their memory |
| `webpw` | reset the web password |
| `reboot` | restart the display |

### Zigbee

| Command | Effect |
|---|---|
| `zb` | state of the module, all devices with values, messages (`log`) |
| `zb list` | device list |
| `zb permit 180` | open pairing for 180 seconds (`zb permit 0` closes it) |
| `zb refresh` | query the state of all devices again |
| `zb nb` | reception per device (RSSI, LQI, last heard), error counters |
| `zb scan` | signal level on every channel |
| `zb channel 20` | change the channel (without a number: show it) |
| `zb txpower 20` | transmit power in dBm |
| `zb poll 60` | poll measurements every 60 s (`0` = off) |
| `zb setup` | set up devices again |
| `zb reboot` | restart the radio module |
| `zb trace on` / `off` | log every switch command and every report with a timestamp |
| `zb diag on` / `off` | write every incoming radio message to the module's log |
| `zb raw {"c":"info"}` | send a command straight to the module |

The results of `nb`, `scan`, `channel` etc. do not appear immediately; afterwards they are listed under `zb` in the
`log` section.

### Voice and ESPHome

| Command | Effect |
|---|---|
| `voice` | state of the voice assistant, microphone level |
| `voice go` | listen immediately, without a wake word |
| `esph` | state of the ESPHome interface, connected peer |

## Screenshot

The display can send its screen over USB as an image. On the PC:

```
python tools/shot.py COM5 image.png          # half resolution (512 × 300), about 30 seconds
python tools/shot.py COM5 image.png full     # full resolution (1024 × 600), about 2 minutes
```

Replace `COM5` with your port. Needs Python with `pyserial`.

## Debug log

For problems that cannot be reproduced on the cable:

1. Switch on **Settings → Info → Troubleshooting (debug log)**.
2. With an SD card the display writes to `panel/logs/`, without a card only to memory.
3. The log can be viewed and downloaded in the editor.
4. **Switch it off** again afterwards.

## The Zigbee module directly

The radio module has its own USB-C port. Through it, it speaks the same commands as JSON lines, e.g. `{"c":"info"}`,
`{"c":"nb"}`, `{"c":"scan"}`. This is only needed when the display is not connected to the PC.

> Open this port **without DTR/RTS** as well.

## What to include in a bug report

- firmware version (Settings → Info) of the display and the Zigbee module
- the output of `debug`
- for Zigbee: the output of `zb` after `zb nb` and `zb scan`
- what you did and what you expected

Please report bugs as an [issue](https://github.com/cyclemat/open-simple-ha-display/issues).
**Remove passwords, tokens and addresses from the output first.**
