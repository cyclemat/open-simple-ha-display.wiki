[🇩🇪 Deutsch](Erste-Schritte) · 🇬🇧 English

# First steps

From a freshly flashed display to the first tile – in about ten minutes.

## 1. Join your home network

After the first boot the display shows the boot screen and then a **“Welcome”** card with the name and password of
its setup Wi-Fi.

1. On your phone join the Wi-Fi **`open-simple-HA-XXXX`**. Setup opens by itself; otherwise go to
   **`http://4.3.2.1/`** in the browser.
2. The factory password is **`panelsat`**. You **must** set your own the first time you open it.
3. Under **Settings → Network** choose your home network and enter the Wi-Fi password.

The display connects to your home network and closes its own Wi-Fi again. From now on you reach it at
**`http://open-simple-ha.local/`** or by its IP address (on the display: gear icon → Info).

> The home network can also be entered directly on the display: gear icon → Network.

## 2. Connect Home Assistant

1. In Home Assistant click your name at the bottom left → **Security** → at the very bottom **Long-lived access
   tokens** → “Create token”. Copy the token – Home Assistant shows it only once.
2. In the display's editor: **Settings → Home Assistant**. Enter the address (e.g. `http://192.168.1.10:8123`),
   paste the token, **“Save and connect”**.
3. The status changes to “connected”.

More: [Connecting Home Assistant](Connecting-Home-Assistant)

## 3. The first tile

1. The editor now lists the Home Assistant devices on the left.
2. Drag a device with the mouse (or your finger) onto the panel in the middle.
3. Adjust size and position, then **Save** at the top.

The tile appears on the display right away. Tap to switch, long-press for the control window.

More: [Editor and tiles](Editor-and-tiles)

## 4. Where to go next

| You want to … | Page |
|---|---|
| run Zigbee devices directly on the display | [Zigbee devices](Zigbee-devices) |
| show a camera or play sounds | [Cameras and sound](Cameras-and-sound) |
| talk to the display | [Voice assistant](Voice-assistant) |
| set brightness, idle mode, top bar | [Settings](Settings) |

## If something does not work

- **The setup page does not open:** briefly switch off mobile data on the phone and open `http://4.3.2.1/` by hand.
- **Forgot the password:** on the display, gear icon → Network → reset the web password.
- **`open-simple-ha.local` is not found:** use the IP address (gear icon → Info).
- More answers: [FAQ](FAQ)
