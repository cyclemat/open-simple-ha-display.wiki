[🇩🇪 Deutsch](Kameras-und-Ton) · 🇬🇧 English

# Cameras and sound *(beta)*

## Cameras

Every camera Home Assistant knows can be shown as a tile. This requires the
[connection to Home Assistant](Connecting-Home-Assistant).

1. In the editor drag the camera entity from the device list onto the panel.
2. Adjust the size – the tile requests the image to fit the tile size.
3. Save.

| Where | Behaviour |
|---|---|
| **Tile** | fetches a new image every **10 seconds** |
| **Tap** | shows the camera **full screen** with continuously refreshed images |

**What it is not:** no smooth video and no sound. The display fetches single images through Home Assistant
(`/api/camera_proxy/…`) and decodes them itself. There is no H.264 and no WebRTC.

**Status:** camera tiles have been seen working on the device with two cameras. Long-term operation and full screen
have not been tested in depth yet.

## Sound

The display has a speaker socket. Connect a **4–8 Ω speaker**.

> Sound is off by default. Enable it under **Settings → Sound → “Enable sound”**. There you also set the volume for
> music and for alert tones separately and can try out gong, beep and alarm.

### Route 1: notification via MQTT

If [MQTT is set up](Zigbee-devices#showing-them-in-home-assistant), the display creates the notification **“Ton”**
(sound) in Home Assistant. The message decides what is played:

| Message | Effect |
|---|---|
| `gong` | gong |
| `beep` | beep |
| `alarm` | alarm tone |
| `stop` | stop playback |
| `doorbell.mp3` | the MP3 file of that name from the **`/sounds`** folder on the SD card |

Example for an automation in Home Assistant:

```yaml
action: notify.send_message
target:
  entity_id: notify.open_simple_ha_ton
data:
  message: gong
```

The exact entity name depends on your display's name – look it up in Home Assistant under
*Devices & services → MQTT*. The **volume** is a separate number entity there.

### Route 2: media player via ESPHome

With the [ESPHome interface](ESPHome-interface) the display shows up as a **media player**. You can then play music,
radio streams and spoken announcements (TTS) from Home Assistant on it – like on any other speaker.

### Your own sounds

Put MP3 files into the `/sounds` folder on the microSD card. The file name is the message (see above).

**Status:** sound output is built, but not yet tested with a speaker attached.
