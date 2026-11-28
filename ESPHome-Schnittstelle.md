🇩🇪 Deutsch · [🇬🇧 English](ESPHome-interface)

# ESPHome-Schnittstelle *(Beta)*

Zusätzlich zu Zugangs-Token und MQTT kann sich das Display bei Home Assistant als **ESPHome-Gerät** melden. Das bringt
zwei Dinge, die über die anderen Wege nicht gehen:

- einen **Media Player** – Musik, Radio und Sprachansagen aus Home Assistant über den Lautsprecher des Displays
- einen **Sprach-Satelliten** – der Sprachassistent läuft dann über diese Schnittstelle

## Einschalten

1. **Einstellungen → Home Assistant → ESPHome-Schnittstelle** → „Als ESPHome-Gerät in Home Assistant erscheinen“.
2. In Home Assistant unter *Einstellungen → Geräte & Dienste* erscheint das Display als **„Entdeckt“** bei ESPHome.
   Auf **Konfigurieren** klicken und bestätigen.
3. Wird es nicht von selbst gefunden: Integration **ESPHome** hinzufügen, als Host die IP-Adresse des Displays,
   Port **6053**. Ein Schlüssel wird nicht abgefragt.

Die Schnittstelle ist **ab Werk aus**.

## Media Player

Nach dem Einrichten gibt es in Home Assistant einen Media Player mit dem Namen des Displays. Er nimmt entgegen:

- **Musik und Streams** (MP3) – über die Medienverwaltung oder die Aktion `media_player.play_media`
- **Ansagen** – z. B. Sprachausgabe über `tts.speak` mit dem Display als Ziel

Voraussetzung: ein Lautsprecher am Display. Der Ton schaltet sich dafür von selbst ein.

## Sprach-Satellit

Stelle beim [Sprachassistenten](Sprachassistent) den **Weg zu Home Assistant** auf „Als ESPHome-Sprach-Satellit“. Dann:

- erscheint das Display in Home Assistant als Sprach-Satellit und lässt sich einer Pipeline zuordnen,
- kannst du das **Aufweckwort** auch aus Home Assistant umstellen,
- funktionieren **Ansagen** und „Gespräch starten“ aus Home Assistant.

## Was daneben bestehen bleibt

Die ESPHome-Schnittstelle ersetzt nichts:

| Weg | bleibt zuständig für |
|---|---|
| Zugangs-Token | Kacheln, Kameras |
| MQTT | Zigbee-Geräte, Display-Helligkeit, Ton-Benachrichtigung |
| ESPHome | Media Player, Sprach-Satellit |

## Sicherheit

Die Verbindung ist **unverschlüsselt** (kein Noise-Schlüssel). Wer in deinem Heimnetz ist, kann sich mit der
Schnittstelle verbinden. Nur in einem Netz einschalten, dem du vertraust.

## Stand

| Funktion | Stand |
|---|---|
| Home Assistant findet das Display und verbindet sich | am Gerät gesehen (Home Assistant 2026.11) |
| Media Player | noch nicht getestet |
| Sprach-Satellit, Ansagen | noch nicht getestet |

## Ist das ESPHome?

Nein. Auf dem Display läuft **kein ESPHome**. Die Schnittstelle ist eine eigene Umsetzung des Protokolls nach der
Beschreibung aus [aioesphomeapi](https://github.com/esphome/aioesphomeapi) (MIT-Lizenz). Sie enthält keinen Code aus
ESPHome. Deshalb kannst du das Display auch nicht mit einer ESPHome-YAML-Datei verändern oder aus dem
ESPHome-Dashboard aktualisieren.
