[🇩🇪 Deutsch](Zigbee-Funk-und-Fehlersuche) · 🇬🇧 English

# Zigbee radio and troubleshooting

**Settings → Zigbee → Radio** – on the display and in the editor. Everything here takes effect immediately and is
stored in the module.

## Settings

| Setting | Meaning |
|---|---|
| **Channel** (11–26) | radio channel of the Zigbee network. On a change the module asks all devices to move along. |
| **Transmit power** | 20 dBm (full) down to −24 dBm. Normally leave it at full. |
| **Poll measurements** | polls power, voltage and energy when a device does not report by itself: off, every 30 s, every minute, every 2, 5 or 10 minutes. |

## Buttons

| Button | Effect |
|---|---|
| **Measure channels** | measures the signal level on all 16 channels (takes a few seconds) |
| **Check reception** | shows signal strength (RSSI), link quality (LQI) and when each device was last heard |
| **Set up devices again** | repeats binding and reporting setup for all devices |
| **Restart module** | restarts the radio module – network and devices are kept |

Results appear under **“Messages of the module”**.

Next to that, three counters run since the module started: **send errors / network errors / unreachable**. If they
keep rising in normal operation, something is wrong with the radio.

## Finding the right channel

Zigbee and Wi-Fi share the **2.4 GHz band**. A Wi-Fi channel is wide and covers several Zigbee channels at once. If
your router transmits where your Zigbee network sits, Zigbee packets get lost.

| Wi-Fi channel | covers Zigbee channel | quiet next to it |
|---|---|---|
| 1 | 11–14 | 15 |
| 6 | 16–19 | 20 |
| 11 | 21–24 | 25, 26 |

**How to proceed:**

1. Press **“Measure channels”**.
2. Under “Messages of the module” read the line with the level per channel. The values are in dBm:
   - around **−110** → quiet
   - above roughly **−90** → occupied
3. Pick a quiet channel that is not right next to an occupied one.
4. Change the **channel** and confirm the prompt. After about 15 seconds the module reports the new channel.

Example from testing – the network was on channel 17, right in the middle of the Wi-Fi:

```
Pegel je Kanal (dBm, eigener Kanal 17): 11:-109 12:-110 … 15:-110 16:-88 17:-71 18:-75 19:-103 20:-110 … 25:-110
```

Channels 16 to 18 are occupied, everything else is quiet. After moving to channel 22 the plug's link quality rose
from 0–5 to 51–66. (The module's own messages are in German.)

> ℹ️ Some devices may only use channel 26 at reduced power, a few not at all. If in doubt use 15, 20 or 25.

### What happens on a channel change

- **Mains-powered devices** (plugs, lamps) move along at once.
- **Battery devices** are asleep and only learn about the change when they next wake up. Operating them once usually
  helps. If a device does not find the network again, it has to be paired again.
- The module keeps the channel after a restart and also uses it when the network is re-formed.

## Judging reception

“Check reception” gives two values per device:

| Value | good | usable | poor |
|---|---|---|---|
| **RSSI** (signal strength) | better than −70 dBm | −70 to −85 dBm | worse than −85 dBm |
| **LQI** (link quality, 0–255) | above 60 | 20–60 | below 20 |

A poor LQI with a decent RSSI points to **interference** (change the channel!), a poor RSSI to **distance, walls or
the antenna**.

## Troubleshooting

| Symptom | Cause and remedy |
|---|---|
| Switching is fast at first, then nothing, then everything arrives at once | The module does not hear the device's acknowledgements and retries. Almost always an **interfered channel** → measure channels, change. |
| A mains-powered device stops reacting entirely, “nothing heard since …” | The device has hung. **Unplug it for 10 seconds.** |
| All channels read around −118 dBm, no device is heard | The receiver hears nothing: check the **antenna** (attached, connector snapped in). |
| A battery device is missing after a channel change | operate it once; otherwise pair it again |
| A device is not found when pairing | move closer to the display, reset the device first, watch the module messages – every join step is listed there |
| “Module does not answer” | check that the module sits properly in its slot, restart the display; check the module's firmware |
| The channel change reports that it failed | the module's firmware is too old → [update the module](Installing#zigbee-module) |
| Measurements (power) do not arrive | enable “Poll measurements”; “Set up devices again” |

### How the display handles fast switching

Switch commands go out **in order** per device: one at a time, and while one is on its way only the **last request**
counts. If a command fails, the module repeats it up to twice. That way an old “on” can no longer arrive after a
newer “off”.

After a tap the tile immediately shows the requested state. If a late report contradicts the last command, the
display discards it for 10 seconds and asks for the real state.

## Re-forming the network

**Settings → Zigbee → “Re-form network”** (on the display only, with a confirmation): the module forgets all devices
and forms a new network on the configured channel. **All devices have to be paired again.** Only needed when nothing
else helps.

## For a closer look

The serial console can log what happens on the radio – see [Diagnostics](Diagnostics): `zb nb`, `zb scan`,
`zb trace on`, `zb diag on`.
