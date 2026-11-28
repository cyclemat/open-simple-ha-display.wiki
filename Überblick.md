🇩🇪 Deutsch · [🇬🇧 English](Overview)

# Überblick

open-simple-HA ist eine Firmware für ein 7-Zoll-Touch-Display, das an der Wand hängt und dein Home Assistant
bedient. Die Seiten mit den Kacheln baust du im Browser – das Display liefert den Editor selbst aus.

## Was es kann

| Bereich | Funktionen |
|---|---|
| **Kacheln** | Licht und Schalter mit Dimmen und Farbe; Sensoren, Klima, Rollläden, Schlösser, Media Player, Szenen, Skripte und mehr *(Beta)*; Kachel-Art „Nur Symbol“ |
| **Seiten** | bis zu acht Seiten, eigenes Hintergrundbild je Seite, Blättern durch Wischen |
| **Kameras** *(Beta)* | Vorschaubild in der Kachel, Vollbild beim Antippen |
| **Zigbee** | Geräte direkt am Display anlernen; sie erscheinen von selbst in Home Assistant |
| **Sprache** *(Beta)* | Sprachassistent mit Mikrofon im Display, Aufweckwort am Gerät oder aus Home Assistant |
| **Ton** *(Beta)* | Hinweistöne, MP3 von der SD-Karte, Media Player für Musik und Ansagen |
| **Editor** | im Browser, auch am Handy; Live-Ansicht des Displays; Symbolkatalog von Home Assistant |
| **Sonstiges** | Ruhezustand mit Bildschirmschoner, Sicherung auf SD-Karte, Update über die Weboberfläche, Tailscale *(Beta)* |

## Wie es mit Home Assistant spricht

Das Display braucht **keine eigene Integration** und kein HACS. Es benutzt drei getrennte Wege, die du einzeln
einschalten kannst:

| Weg | Wofür | Was du brauchst |
|---|---|---|
| **WebSocket-API mit Zugangs-Token** | Geräte aus Home Assistant als Kacheln zeigen und bedienen, Kameras, Sprachassistent | ein langlebiges Zugangs-Token |
| **MQTT** | Zigbee-Geräte des Displays nach Home Assistant melden; Display-Helligkeit, Ton, Lautstärke als Geräte | Add-on „Mosquitto broker“ |
| **ESPHome-Schnittstelle** *(Beta)* | Media Player, Sprach-Satellit | nichts – Home Assistant findet das Display selbst |

Für den Anfang reicht der erste Weg.

## Was du brauchst

- **Display:** Elecrow CrowPanel Advanced 7" (ESP32-P4), Platine V1.2, 1024 × 600
- **Zigbee** (optional): das ESP32-H2-Funkmodul von Elecrow für den Steckplatz des Displays, mit aufgesteckter Antenne
- **Home Assistant** im selben Netzwerk
- **Lautsprecher** (optional, 4–8 Ω) für Töne und gesprochene Antworten
- **microSD-Karte** (optional) für Sicherung, eigene Töne und das Debug-Log
- Zum Aufspielen: PC mit Chrome oder Edge und ein USB-C-Datenkabel

> Getestet ist bisher nur das 7"-Panel in Revision V1.2. Die 9"- und 10,1"-Varianten von Elecrow sind ungetestet.

## Stand

Am echten Gerät laufen: Start, WLAN, Kacheln aus Home Assistant, Kamera-Kacheln, Zigbee-Steckdose und Taster (auch
schnelles Schalten), Zigbee-Geräte in Home Assistant, Kanalwechsel, Spracherkennung über das Mikrofon.

Alles, was mit *(Beta)* markiert ist, ist eingebaut, aber noch nicht oder nur kurz getestet. Den genauen Stand zeigt
das [CHANGELOG](https://github.com/cyclemat/open-simple-ha-display/blob/main/CHANGELOG.md).

## Woher es kommt

Das Display ist aus dem Camper-Projekt [Simple Open Camper](https://github.com/cyclemat/simple-open-camper)
entstanden. Dort steuert dasselbe Panel einen Wohnwagen ganz ohne Home Assistant. open-simple-HA nimmt dieselbe
Oberfläche und denselben Editor – aber nur für Home Assistant.

**Weiter:** [Installation](Installation)
