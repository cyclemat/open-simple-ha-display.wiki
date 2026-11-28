[🇩🇪 Deutsch](Zigbee-Geräteliste) · 🇬🇧 English

# Zigbee device list

Which Zigbee devices should work with the display – <!--zb:head-->**4635 devices from 483 manufacturers**<!--/zb:head-->.

**By manufacturer:**
<!--zb:nav-->
[A](Zigbee-Liste-A) ·
[B–D](Zigbee-Liste-B-D) ·
[E–G](Zigbee-Liste-E-G) ·
[H](Zigbee-Liste-H) ·
[I–K](Zigbee-Liste-I-K) ·
[L–M](Zigbee-Liste-L-M) ·
[N–O](Zigbee-Liste-N-O) ·
[P](Zigbee-Liste-P) ·
[Q–R](Zigbee-Liste-Q-R) ·
[S](Zigbee-Liste-S) ·
[T](Zigbee-Liste-T) ·
[U–Z](Zigbee-Liste-U-Z)
<!--/zb:nav-->

> 💡 To find a device: open the manufacturer's page and search for the model name with **Ctrl+F**. Many low-cost
> devices are listed under **Tuya** (page T), even if the box carries a different name.

## ⚠️ How to read the list

The list is **computed, not tested**. The Zigbee module ships with Zigbee2MQTT's device database
(zigbee-herdsman-converters <!--zb:ver-->26.133.0<!--/zb:ver-->). For every device in it we checked whether the module's firmware can handle
its values. Only two have been tested on real hardware so far.

<!--zb:status-->
| Symbol | Meaning | Count |
|---|---|---|
| ⭐ | **tested** – works on real hardware | 2 |
| ✅ | **should work** – the device is recognised and the firmware can handle its main function | 3826 |
| 🟡 | **basic functions** – recognised, but part of it is probably missing (see below) | 597 |
| ❔ | **uncertain** – recognised, but the main function is not implemented (yet) | 210 |
<!--/zb:status-->

**To be honest:** “✅ should work” is a well-founded expectation, not a promise. If you try a device – whether it
works or not – please report back as an [issue](https://github.com/cyclemat/open-simple-ha-display/issues). Then ✅
becomes ⭐, or the bug gets fixed.

## Tested ⭐

| Manufacturer | Model | Device |
|---|---|---|
| Tuya | `TS011F_plug_1` | plug with power metering (e.g. Zbeacon TS011F) – switching, power, voltage, current, energy |
| Moes | `ERS-10TZBVB-AA` | button (reports as HOBEIAN ZG-101ZL) – pairing, battery, button press |

## What the firmware handles

| Function | Values |
|---|---|
| Switching | on/off, also with several channels (double switches) |
| Light | brightness, colour temperature, colour |
| Metering | power, voltage, current, energy |
| Sensors | temperature, humidity, pressure, illuminance, battery |
| Detectors | motion/presence, door/window contact, water, smoke, gas, carbon monoxide, vibration, tamper |
| Covers | position |
| Heating | current temperature, target temperature |
| Buttons | button press as an action (on, off, brighter, darker, scene …) |
| **Tuya devices** | all values through the data point table from the database – settings included |

## When a device gets 🟡 or ❔

- **🟡 Aqara / Xiaomi:** the standard values arrive. Values these devices report in their own way (often battery,
  device temperature, special functions) are probably missing.
- **🟡 Radiator thermostats without a Tuya table:** temperatures yes, mode and schedules probably not.
- **🟡 Devices whose values are only known after pairing:** the database knows them only roughly.
- **🟡 Air quality sensors** (CO₂, particulates, VOC): temperature and humidity yes, the air quality values probably
  not.
- **❔ Locks and fans:** the main function is not implemented yet.
- **❔ Devices without a known main function:** sirens, special devices, pure repeaters.

Settings such as “behaviour after a power cut” or light effects usually cannot be changed on non-Tuya devices. That
does not affect the rating – the main function still works.

## Breakdown by type

<!--zb:kinds-->
| Type | Count |
|---|---|
| Light | 1757 |
| Switch/plug | 706 |
| Button/remote | 365 |
| Sensor | 336 |
| Plug/switch with metering | 294 |
| Climate | 241 |
| Motion/presence | 239 |
| Cover | 192 |
| Door/window contact | 130 |
| Other | 96 |
| Smoke/gas | 93 |
| Water leak | 69 |
| Lock | 51 |
| Power meter | 49 |
| Vibration, Fan | 17 |
<!--/zb:kinds-->

## The largest manufacturers

<!--zb:vendors-->Philips (607) · Tuya (449) · Aqara (176) · Innr (120) · IKEA (101) · Gledopto (92) · Heiman (82) · EFEKTA (76) · Schneider Electric (74) · Sunricher (72) · SONOFF (68) · Namron (63) · LEDVANCE (53) · Moes (51) · ADEO (50) · OSRAM (43) · HOBEIAN (42) · ShinaSystem (41) · ORVIBO (40) · Paulmann (37)<!--/zb:vendors-->

## My device is not in the list

Then the database does not know it. It can still be paired: the module interviews the device and handles whatever
it reports in the standard way. On/off, brightness, temperature and the like often work anyway.

## Source and licence

The device data comes from [zigbee-herdsman-converters](https://github.com/Koenkk/zigbee-herdsman-converters) (MIT
licence), the device database of [Zigbee2MQTT](https://www.zigbee2mqtt.io/supported-devices/). The rating is our own
analysis for this project.

**See also:** [Zigbee devices](Zigbee-devices) · [Zigbee radio and troubleshooting](Zigbee-radio-and-troubleshooting)
