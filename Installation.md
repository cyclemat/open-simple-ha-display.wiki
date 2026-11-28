🇩🇪 Deutsch · [🇬🇧 English](Installing)

# Installation

Die Firmware kommt per USB aufs Display – am einfachsten mit dem Web-Flasher, ganz ohne Programmierumgebung.

## Web-Flasher

1. Den Flasher öffnen: **[cyclemat.github.io/open-simple-ha-display/flasher](https://cyclemat.github.io/open-simple-ha-display/flasher/)**
   – nichts herunterladen, nichts installieren.
2. Er braucht **Chrome oder Edge am PC** – Firefox und Safari können kein USB-Flashen.
3. In der Karte „open-simple-HA Display“ die **Sprache der Firmware** wählen: Deutsch oder English.
4. Das Display per **USB-C-Datenkabel** an den PC anschließen (die Buchse des Displays, nicht die des Zigbee-Moduls).
5. Den passenden Knopf drücken, im Fenster des Browsers den seriellen Anschluss wählen und warten, bis
   „Installation abgeschlossen“ erscheint. Das Display startet danach neu.

| Knopf | Wann | Wirkung |
|---|---|---|
| **Nur Firmware (Update)** | eingerichtetes Gerät | Einstellungen, WLAN, Kacheln und Token bleiben erhalten |
| **Komplett (neu einrichten)** | neues Gerät | richtet alles neu ein – **löscht alle Einstellungen** |

**Hängt es bei „Connecting …“?** Am Display **BOOT** gedrückt halten, kurz **RESET** drücken, BOOT loslassen. Dann
noch einmal versuchen.

### Ohne Internet

Das [Repository herunterladen](https://github.com/cyclemat/open-simple-ha-display/archive/refs/heads/main.zip),
entpacken und **`flasher.bat`** doppelklicken. Derselbe Flasher öffnet sich dann lokal unter
`http://localhost:8766/flasher/`.

## Zigbee-Modul

Das Funkmodul ESP32-H2 hat eine eigene Firmware und im Flasher eine eigene Karte *(Beta)*.

- Über die **USB-C-Buchse des Moduls** aufspielen, nicht die des Displays.
- Reihenfolge: **erst das Modul, dann das Display.**
- „Nur Firmware (Update)“ behält das Zigbee-Netz und alle angelernten Geräte.
- „Komplett“ mit „Gerät löschen“ entfernt das Zigbee-Netz – alle Geräte müssen neu angelernt werden.

## Die Dateien im Ordner `release/`

| Datei | Inhalt | Adresse |
|---|---|---|
| `open-simple-ha-display.bin` | Display komplett, **deutsch** | `0x0` |
| `open-simple-ha-display-en.bin` | Display komplett, **englisch** | `0x0` |
| `ota/open-simple-ha-display.bin` | nur die Firmware, deutsch – für das Update | `0x10000` |
| `ota/open-simple-ha-display-en.bin` | nur die Firmware, englisch | `0x10000` |
| `zigbee-modul-h2.bin` | Zigbee-Modul komplett (Programm + Gerätetreiber) | `0x0` |
| `ota/zigbee-modul-h2.bin` | Zigbee-Modul, nur das Programm | `0x10000` |
| `zb_drivers.bin` | Gerätetreiber des Zigbee-Moduls | `0x1F0000` |

## Update ohne Kabel

Ein eingerichtetes Display lässt sich über die Weboberfläche aktualisieren:

1. Editor öffnen (`http://open-simple-ha.local/`).
2. **Einstellungen → Info → Firmware-Datei wählen** – die Datei aus `release/ota/`.
3. Warten, bis das Display neu startet. Alle Einstellungen bleiben erhalten.

Das Zigbee-Modul lässt sich nur per USB aktualisieren.

## Selbst bauen

Du brauchst [PlatformIO](https://platformio.org/) mit
[pioarduino](https://github.com/pioarduino/platform-espressif32).

```
pio run -t upload                       # Display, deutsch (Umgebung ha-display-p4)
pio run -e ha-display-p4-en -t upload   # Display, englisch
pio run -d h2 -t upload                 # Zigbee-Modul, über dessen eigene USB-C-Buchse
```

Danach legt `python tools/make_release.py` die gebauten Dateien in `release/` ab und schreibt die Manifeste des
Flashers.

**Weiter:** [Erste Schritte](Erste-Schritte)
