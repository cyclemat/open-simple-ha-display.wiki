[🇩🇪 Deutsch](Zigbee-Geräte) · 🇬🇧 English

# Zigbee devices

With the **ESP32-H2** radio module in the slot on the back, the display itself is a Zigbee coordinator. Lamps,
plugs, buttons and sensors then connect directly to the display – no Zigbee2MQTT and no Zigbee stick.

## Requirements

- Elecrow's ESP32-H2 module sits in the display's module slot.
- The **antenna is attached to the module.**
- The module runs the firmware from this project (see [Installing](Installing#zigbee-module)).
- **Settings → Zigbee → “Use Zigbee module”** is switched on.

Under “Radio module” the display shows the state: module found, network ready, channel and PAN ID.

## Pairing devices

1. **Settings → Zigbee → “Pair device”** – on the display or in the editor. The network is open for **3 minutes**.
2. Put the device into **pairing mode**:
   - plugs and buttons: hold the button until the LED blinks fast
   - lamps: switch off and on several times in a row (5–6 times, depending on the maker)
   - sensors: press the small button or the reset hole for a few seconds
3. The module detects the device, interviews it and sets up its reports. The individual steps are listed under
   **“Messages of the module”**.
4. The device appears in the list – in the editor also in the device list on the left, ready to be dragged onto the
   panel as a tile.

The module ships with Zigbee2MQTT's device database (several thousand devices). Known devices therefore get the right
values and settings automatically.

📋 **Which devices should work:** [Zigbee device list](Zigbee-device-list)

## Managing a device

Tap the device, or use the buttons next to it in the editor:

| Action | Effect |
|---|---|
| **Name** | a custom name, stored in the module and used in Home Assistant too |
| **Current values** | everything the device reports: state, power, temperature, battery … |
| **Settings** | adjustable values of the device (e.g. behaviour after a power cut); fetched from the device when opened |
| **Remove** | the device leaves the Zigbee network and is removed from Home Assistant |

## Showing them in Home Assistant

The display's Zigbee devices appear in Home Assistant through **MQTT**.

1. In Home Assistant install and start the **Mosquitto broker** add-on.
2. Under *Devices & services* set up the **MQTT integration** (Home Assistant usually suggests it by itself).
3. Create a user for the display (in Home Assistant under *Settings → People → Users*).
4. In the display's editor: **Settings → MQTT** → broker address (that of Home Assistant), port `1883`, user and
   password.

After that *Devices & services → MQTT* shows:

- every Zigbee device as its own device – **lamps and plugs switchable**, all readings as sensors
- the **display itself** with brightness, sound and volume

The devices have fixed identifiers. No duplicates appear, not even after a restart or an update.

### What does not work

- **Settings** of a Zigbee device can only be changed on the display or in the editor, not from Home Assistant.
- **Button actions** arrive in Home Assistant as a plain sensor (`action`), not as an event.

## Tips for a stable network

- **Mains-powered devices** (plugs, lamps) relay radio packets and extend the range. Battery devices do not.
- Lamps that are cut off at the wall switch are missing from the network as relays.
- Do not mount the module's antenna directly behind metal.
- If something reacts sluggishly: check the **channel** first – see
  [Zigbee radio and troubleshooting](Zigbee-radio-and-troubleshooting).
