[🇩🇪 Deutsch](Häufige-Fragen) · 🇬🇧 English

# FAQ

## General

**Do I need an integration or HACS?**
No. The display signs in to Home Assistant with an access token. For the display's Zigbee devices you additionally
need the MQTT broker, which Home Assistant offers as an add-on.

**Which displays are supported?**
The Elecrow CrowPanel Advanced 7" (ESP32-P4), board V1.2, is tested. The 9" and 10.1" variants are untested.

**Does it work without the Zigbee module?**
Yes. The module is only needed if Zigbee devices should connect directly to the display. Zigbee devices that already
belong to Home Assistant (ZHA, Zigbee2MQTT) are shown as tiles like any other device.

**Can I run Zigbee devices on the display and ZHA or Zigbee2MQTT at the same time?**
Yes, those are separate networks. A device can only ever be in one network, though. Put the networks on different
channels.

**Is the user interface available in English?**
Yes, as a separate firmware – pick the language in the flasher. The English version has not been fully reviewed on
the device yet.

**What does *(beta)* mean?**
Built in, but not yet or only briefly tested on real hardware.

## Setup

**I cannot reach the setup page.**
Join the Wi-Fi `open-simple-HA-XXXX`, switch off mobile data on the phone and open `http://4.3.2.1/`.

**What is the password?**
`panelsat` from the factory. You must set your own the first time you open it.

**I forgot the web password.**
On the display: gear icon → Network → reset. Or through the serial console: `webpw`.

**`open-simple-ha.local` is not found.**
Some networks and devices do not resolve `.local` names. Use the IP address (on the display: gear icon → Info).

**The display should join a different Wi-Fi.**
On the display: gear icon → Network → choose the home network again.

## Home Assistant

**The status says the token was rejected.**
The token was copied incorrectly or deleted in Home Assistant. Create a new one and enter it.

**My Home Assistant uses `https://` with a self-signed certificate.**
The display does not accept that. On the home network use `http://` with the IP address.

**A tile stays empty or shows “unavailable”.**
The entity was renamed or deleted in Home Assistant, or the device itself is unavailable there.

**Can I operate alarm panels that need a code?**
No, not yet.

**The camera is jerky.**
That is by design: it is an image sequence, not video. The tile fetches an image every 10 seconds.

## Zigbee

**Devices react late – fast at first, then nothing, then everything at once.**
The Zigbee channel suffers interference, usually from Wi-Fi. **Settings → Zigbee → Radio → “Measure channels”** and
move to a quiet channel. See [Zigbee radio and troubleshooting](Zigbee-radio-and-troubleshooting).

**A device cannot be paired.**
Move closer to the display, reset the device and watch “Messages of the module”. If no join attempt shows up there at
all, the device is not in pairing mode or the radio is disturbed.

**The module does not hear a single device.**
Check the antenna: it must be attached to the module.

**Zigbee devices do not appear in Home Assistant.**
Check MQTT: is the Mosquitto broker running, is the MQTT integration set up, are address, user and password on the
display correct?

**A battery device is missing after a channel change.**
Operate it once. If that does not help, pair it again.

**Do I have to pair all devices again after a firmware update?**
No. “Firmware only (update)” keeps the network and all devices – for the display as well as for the module.

## Voice and sound

**The voice assistant starts by itself.**
Raise “Wake word – strictness”.

**Can I use a wake word in my own language?**
The display only has English models. For another word choose “Wake word: from Home Assistant” and set up
openWakeWord there.

**I hear nothing.**
Speaker (4–8 Ω) connected? “Enable sound” set under Settings → Sound? Check the volume.

## Maintenance

**How do I update?**
With the web flasher (“Firmware only”) or without a cable in the editor under Settings → Info. Settings are kept.

**How do I reset everything?**
Flash “Complete (set up from scratch)” in the web flasher. That erases all settings.

**How do I back up my settings?**
Settings → Backup, to the microSD card. The Home Assistant access token is not included.

**Where do I report a bug?**
As an [issue on GitHub](https://github.com/cyclemat/open-simple-ha-display/issues) – ideally with the details from
the [Diagnostics](Diagnostics) page.
