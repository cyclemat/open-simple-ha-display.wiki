🇩🇪 Deutsch · [🇬🇧 English](Settings)

# Einstellungen

Alle Einstellungen gibt es an zwei Stellen mit demselben Aufbau:

- **im Editor** im Browser (`http://open-simple-ha.local/` → Einstellungen)
- **am Display** über das Zahnrad oben rechts

Sie werden dauerhaft gespeichert und überstehen Neustart und Firmware-Update.

## Netzwerk

| Einstellung | Bedeutung |
|---|---|
| **Heimnetz** | WLAN des Hauses auswählen und Passwort eintragen |
| **Netzwerkname** | Name des Displays im Netz – ab Werk `open-simple-ha`, erreichbar als `open-simple-ha.local` |
| **Webinterface (Editor)** | Zugangspasswort des Editors; am Display lässt es sich zurücksetzen |
| **Tailscale** *(Beta)* | Display tritt deinem Tailnet bei – Editor von unterwegs ohne offenen Port. Einrichten im Editor. |

Das Display hängt im Betrieb nur im Heimnetz. Sein eigenes WLAN `open-simple-HA-XXXX` öffnet es ausschließlich zum
Einrichten.

## Home Assistant

| Einstellung | Bedeutung |
|---|---|
| **Mit Home Assistant verbinden** | Verbindung ein/aus |
| **Adresse**, **Zugangs-Token** | siehe [Home Assistant verbinden](Home-Assistant-verbinden) |
| **Stand** | aktueller Verbindungszustand |
| **Token löschen** | trennt die Verbindung und entfernt das gespeicherte Token |
| **Sprachassistent** *(Beta)* | siehe [Sprachassistent](Sprachassistent) |
| **ESPHome-Schnittstelle** *(Beta)* | siehe [ESPHome-Schnittstelle](ESPHome-Schnittstelle) |

## MQTT

| Einstellung | Bedeutung |
|---|---|
| **MQTT-Broker** | Adresse, Port, Benutzer und Passwort des Brokers (bei Home Assistant: Add-on „Mosquitto broker“) |
| **Basis-Topic** | unter diesem Topic meldet das Display seine Geräte – Vorgabe `open-simple-ha` |

MQTT brauchst du nur, wenn Zigbee-Geräte des Displays in Home Assistant erscheinen sollen oder Home Assistant das
Display steuern soll (Helligkeit, Ton).

## Anzeige

| Einstellung | Bedeutung |
|---|---|
| **Helligkeit** | Helligkeit im Betrieb |
| **Ruhezustand** | nach welcher Zeit das Display ruht und was es dann zeigt: *Abdunkeln*, *Schwarz*, *Dunkle Uhr*, *Hüpfendes Logo*, *Ball-Duell* |
| **Uhrzeit** | Zeit von Hand stellen, falls kein Internet da ist (nur am Display) |
| **Kopfleiste** | „Nur das Einstellungs-Symbol zeigen“ blendet Seitenreiter, Uhr und Statussymbole aus. Kacheln und Hintergrund reichen dann bis ganz nach oben; Seiten wechselst du durch Wischen, Punkte unten zeigen die Seite. |

Im Editor zusätzlich: eigenes Logo für den Bildschirmschoner, Hintergrundbilder, eigene Symbole.

## Ton

| Einstellung | Bedeutung |
|---|---|
| **Ton einschalten** | ab Werk aus |
| **Lautstärke Musik**, **Lautstärke Hinweistöne** | getrennt einstellbar |
| **Hinweistöne** | Gong, Piepton, Alarm zum Probehören; Stopp |

Siehe [Kameras und Ton](Kameras-und-Ton).

## Zigbee

| Einstellung | Bedeutung |
|---|---|
| **Zigbee-Modul verwenden** | Funkmodul ein/aus |
| **Gerät anlernen** | öffnet das Netz für 3 Minuten |
| **Funk** | Kanal, Sendeleistung, Messwerte abfragen, Kanäle messen, Empfang prüfen |
| **Geräte** | Werte, Einstellungen, Name, Entfernen |
| **Meldungen des Moduls** | Protokoll des Funkmoduls |
| **Netz neu bilden** | nur am Display – alle Geräte müssen danach neu angelernt werden |

Siehe [Zigbee-Geräte](Zigbee-Geräte) und [Zigbee-Funk und Fehlersuche](Zigbee-Funk-und-Fehlersuche).

## Sicherung

Sichert Layout, Namen, Einstellungen, Logo und Hintergründe auf die **microSD-Karte** und spielt sie von dort zurück.

- WLAN- und MQTT-Passwörter stehen in der Sicherung **lesbar**. Die Karte entsprechend aufbewahren.
- Das **Zugangs-Token von Home Assistant ist nicht enthalten** und muss nach dem Zurückspielen neu eingetragen werden.

## Info

- Firmware-Version, IP-Adresse, WLAN-Signal, freier Speicher, Laufzeit
- **Firmware-Update** (im Editor): Datei aus `release/ota/` wählen
- **Funkmodul (ESP32-C6)**: der WLAN-Chip des Displays; das Display prüft dessen Firmware selbst
- **Fehlersuche (Debug-Log)**: ab Werk aus – siehe [Diagnose](Diagnose)

## Auf Werkseinstellungen zurück

Im Web-Flasher „Komplett (neu einrichten)“ aufspielen – das löscht alle Einstellungen. Siehe
[Installation](Installation).
