🇩🇪 Deutsch · [🇬🇧 English](Cameras-and-sound)

# Kameras und Ton *(Beta)*

## Kameras

Jede Kamera, die Home Assistant kennt, lässt sich als Kachel zeigen. Voraussetzung ist die
[Verbindung zu Home Assistant](Home-Assistant-verbinden).

1. Im Editor die Kamera-Entität aus der Geräteliste aufs Panel ziehen.
2. Größe anpassen – die Kachel fordert das Bild passend zur Kachelgröße an.
3. Speichern.

| Wo | Verhalten |
|---|---|
| **Kachel** | holt alle **10 Sekunden** ein neues Bild |
| **Antippen** | zeigt die Kamera im **Vollbild** mit laufend neuen Bildern |

**Was es nicht ist:** kein flüssiges Video und kein Ton. Das Display holt Einzelbilder über Home Assistant
(`/api/camera_proxy/…`) und dekodiert sie selbst. H.264 und WebRTC gibt es nicht.

**Stand:** Kamera-Kacheln sind am Gerät mit zwei Kameras gesehen worden. Dauerbetrieb und Vollbild sind noch nicht
ausführlich getestet.

## Ton

Das Display hat eine Lautsprecher-Buchse. Schließe einen **Lautsprecher mit 4–8 Ω** an.

> Ton ist ab Werk aus. Einschalten: **Einstellungen → Ton → „Ton einschalten“**. Dort stellst du auch die Lautstärke
> für Musik und für Hinweistöne getrennt ein und kannst Gong, Piepton und Alarm probehören.

### Weg 1: Benachrichtigung über MQTT

Ist [MQTT eingerichtet](Zigbee-Geräte#in-home-assistant-anzeigen), legt das Display in Home Assistant die
Benachrichtigung **„Ton“** an. Die Nachricht bestimmt, was gespielt wird:

| Nachricht | Wirkung |
|---|---|
| `gong` | Gong |
| `beep` | Piepton |
| `alarm` | Alarmton |
| `stop` | Wiedergabe beenden |
| `klingel.mp3` | die MP3-Datei dieses Namens aus dem Ordner **`/sounds`** der SD-Karte |

Beispiel für eine Automation in Home Assistant:

```yaml
action: notify.send_message
target:
  entity_id: notify.open_simple_ha_ton
data:
  message: gong
```

Der genaue Name der Entität hängt vom Namen deines Displays ab – in Home Assistant unter
*Geräte & Dienste → MQTT* nachsehen. Die **Lautstärke** ist dort eine eigene Zahl-Entität.

### Weg 2: Media Player über ESPHome

Mit der [ESPHome-Schnittstelle](ESPHome-Schnittstelle) erscheint das Display als **Media Player**. Dann kannst du
Musik, Radio-Streams und Sprachansagen (TTS) aus Home Assistant darauf abspielen – wie auf jedem anderen Lautsprecher.

### Eigene Töne

MP3-Dateien in den Ordner `/sounds` auf der microSD-Karte legen. Der Dateiname ist die Nachricht (siehe oben).

**Stand:** Tonausgabe ist gebaut, aber noch nicht mit einem angeschlossenen Lautsprecher getestet.
