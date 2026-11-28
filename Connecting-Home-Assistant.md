[🇩🇪 Deutsch](Home-Assistant-verbinden) · 🇬🇧 English

# Connecting Home Assistant

The display signs in to Home Assistant's WebSocket API with a **long-lived access token**. You need neither an
integration nor HACS.

## Creating a token

1. In Home Assistant click your name at the bottom left.
2. **Security** tab → scroll to the very bottom to **Long-lived access tokens**.
3. **“Create token”**, give it a name (e.g. “Hallway display”).
4. **Copy the token right away** – Home Assistant shows it only this once.

> 💡 Create a dedicated Home Assistant user for the display. The display then only sees and controls what that user
> may, and you can block its access separately at any time.

## Entering it on the display

In the editor: **Settings → Home Assistant**

| Field | Content |
|---|---|
| **Connect to Home Assistant** | switch on |
| **Address** | e.g. `http://192.168.1.10:8123` or `http://homeassistant.local:8123` |
| **Access token** | paste the copied token |

Then **“Save and connect”**. The status shows “Connected”.

This also works on the display itself (gear icon → Home Assistant). As the token is very long, pasting it in the
browser is more convenient.

### Security

- The token is stored in the display and **never shown again**.
- The **SD card backup does not contain the token** – after restoring you have to enter it again.
- If a token has fallen into the wrong hands: delete it in Home Assistant and create a new one.

### Encrypted connection

`https://` works with a **publicly valid certificate** (e.g. Let's Encrypt, Nabu Casa). Self-signed certificates are
not accepted – on the home network use `http://` with the IP address instead.

## What the display subscribes to

The display subscribes **only to the devices placed as tiles**. The full device list is fetched by the browser when
you open the editor – nothing of it stays stored in the display. That saves memory and network load, even with very
large installations.

## Supported device types

| Type | Tile | Control |
|---|---|---|
| `light`, `switch`, `input_boolean` | light/switch tile | tap, long-press for brightness and colour |
| `sensor`, `binary_sensor` | value tile | display only |
| `climate` | value tile | target temperature, mode |
| `cover` | value tile | open, close, stop, position |
| `lock` | value tile | lock and unlock |
| `media_player` | value tile | playback, volume |
| `scene`, `script`, `button` | value tile | trigger |
| `fan`, `vacuum` | value tile | on/off, speed / start and return |
| `number`, `select`, `input_number`, `input_select` | value tile | value / selection |
| `alarm_control_panel` | value tile | arm/disarm – **not** with a code |
| `camera` | camera tile | preview, full screen |

Further types shown as value tiles: `automation`, `timer`, `counter`, `humidifier`, `water_heater`, `valve`,
`siren`, `lawn_mower`, `update`, `weather`, `person`, `device_tracker`, `sun`.

Lights and switches are tested on the device, everything else is *(beta)*.

## The display in Home Assistant

If **MQTT** is set up as well (see [Zigbee devices](Zigbee-devices)), the display creates itself as a device in
Home Assistant:

| Entity | Effect |
|---|---|
| **Display** (light) | screen on/off, brightness |
| **Ton** (notification) | play an alert tone or an MP3 |
| **Volume** (number) | set the volume |

That lets you use the display in automations – e.g. darken it at night or play a gong when the doorbell rings.

## No data loop

The display hands its Zigbee devices to Home Assistant via MQTT. The same devices must not come back through the
WebSocket API – otherwise everything would run in a circle.

- The display reports **only** what is attached to its own Zigbee module, and itself.
- It **recognises** its own devices and does not offer them again in the device list.
- When you remove a Zigbee device on the display, it is removed from Home Assistant too – even later, if the display
  was off in between.

## Troubleshooting

The status line (German firmware in quotes, English wording may differ slightly):

| Status | Cause |
|---|---|
| waiting for Wi-Fi | the display is not on the home network yet |
| address invalid | check the address: `http://` or `https://`, name or IP, port (usually `:8123`) |
| … not reachable | Home Assistant is off, the address is wrong or it is on a different network |
| token rejected | the token was copied incorrectly or deleted in Home Assistant – create a new one |
| disconnected, reconnecting | connection interrupted (e.g. Home Assistant restarting) – the display retries by itself |
| connected, but a tile is empty | the entity was renamed or deleted in Home Assistant – create the tile again |
