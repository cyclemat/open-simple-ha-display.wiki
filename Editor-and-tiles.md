[🇩🇪 Deutsch](Editor-und-Kacheln) · 🇬🇧 English

# Editor and tiles

The editor runs in the browser and is served by the display itself: **`http://open-simple-ha.local/`**. It also
works on a phone (turn it sideways and the panel gets bigger).

## Layout of the editor

| Area | Content |
|---|---|
| **Left: devices** | every device the display knows – from Home Assistant and from its own Zigbee module; with search |
| **Middle: panel** | the current page at original size (1024 × 600) |
| **Right: properties** | settings of the selected tile |
| **Top** | pages, grid, undo, save, settings |

Changes only take effect after **Save** (Ctrl+S). **Undo** with Ctrl+Z.

## Creating and arranging tiles

- **Create:** drag a device from the list onto the panel.
- **Move:** drag the tile. The **grid** (off, 4, 8 or 16 px) makes tiles snap.
- **Resize:** drag the edge of the tile.
- **Move to another page:** in the properties under “Page”.
- **Delete:** select the tile → Remove.

## Tile types

### Lights and switches
The tile shows the **real light colour** as a gradient and the brightness as a bar from the bottom.

- **Tap** switches on and off.
- **Long-press** opens brightness, colour temperature and colour.

### Value tile *(beta)*
For everything else: sensors, binary sensors, climate, covers, locks, media players, scenes, scripts, fans, vacuums,
alarm panels, numbers, selects, buttons.

- The tile shows icon, value, name and a grey subline.
- **Tapping** opens a control window that fits the device type – e.g. target temperature for a thermostat,
  open/close/stop for a cover.

### Icon only
Enable it in the properties under **Appearance**. The tile then has no frame and no text, just the icon.

- The icon fills the tile and grows with it (minimum 40 × 40 px).
- The **colour shows the state** (on = amber or the light's colour).
- Tap and long-press work like on the normal tile.
- Ideal on a **floor plan used as the background image**: every light sits where it hangs in the room.

### Camera *(beta)*
See [Cameras and sound](Cameras-and-sound).

## What the tile shows

| Display | Meaning |
|---|---|
| half transparent | device unavailable |
| value in red | below 15 % (e.g. battery) |
| coloured fill from the bottom | level or brightness |

## Pages and backgrounds

- Up to **eight pages**. On the display you change pages with the tabs in the top bar or by **swiping**.
- Every page can have its own **background image** (upload it in the editor).
- The **top bar** can be switched to “settings icon only” – tiles and background then reach the very top and dots
  at the bottom show the page. See [Settings](Settings).

## Icons

Every tile has an icon. You can choose from:

- the **built-in** icons (Phosphor Icons),
- **your own PNG images** to upload,
- **Home Assistant's icon catalogue** *(beta)* via the **HA** button: search by the English name (as after `mdi:`),
  pick one – the icon is loaded onto the display. The browser needs internet access for that.

Up to **96 custom icons** fit on the display.

## Live view

At **`http://open-simple-ha.local/live`** you see the display in the browser and can operate it from there.

## From anywhere

With **Tailscale** *(beta)* (Settings → Network → Tailscale) the display joins your tailnet. The editor is then
reachable from anywhere at the display's 100.x address – without an open port on your router.
