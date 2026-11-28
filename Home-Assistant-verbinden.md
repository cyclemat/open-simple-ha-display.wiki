🇩🇪 Deutsch · [🇬🇧 English](Connecting-Home-Assistant)

# Home Assistant verbinden

Das Display meldet sich mit einem **langlebigen Zugangs-Token** an der WebSocket-API von Home Assistant an. Eine
Integration oder HACS brauchst du dafür nicht.

## Token erstellen

1. In Home Assistant unten links auf deinen Namen klicken.
2. Reiter **Sicherheit** → ganz nach unten zu **Langlebige Zugangs-Token**.
3. **„Token erstellen“**, einen Namen vergeben (z. B. „Display Flur“).
4. Das Token **sofort kopieren** – Home Assistant zeigt es nur dieses eine Mal.

> 💡 Lege für das Display einen eigenen Benutzer in Home Assistant an. Dann sieht und schaltet das Display nur, was
> dieser Benutzer darf, und du kannst den Zugang jederzeit getrennt sperren.

## Im Display eintragen

Im Editor: **Einstellungen → Home Assistant**

| Feld | Inhalt |
|---|---|
| **Mit Home Assistant verbinden** | Schalter ein |
| **Adresse** | z. B. `http://192.168.1.10:8123` oder `http://homeassistant.local:8123` |
| **Zugangs-Token** | das kopierte Token einfügen |

Dann **„Speichern und verbinden“**. Der Stand zeigt „verbunden“.

Das geht auch am Display selbst (Zahnrad → Home Assistant). Weil das Token sehr lang ist, ist das Einfügen im
Browser bequemer.

### Sicherheit

- Das Token wird im Display gespeichert und **nirgends wieder angezeigt**.
- Die **Sicherung auf SD-Karte enthält das Token nicht** – nach dem Zurückspielen musst du es neu eintragen.
- Ist ein Token in falsche Hände geraten: in Home Assistant löschen und ein neues erstellen.

### Verschlüsselte Verbindung

`https://` funktioniert mit einem **öffentlich gültigen Zertifikat** (z. B. Let’s Encrypt, Nabu Casa). Selbst
signierte Zertifikate werden nicht angenommen – im Heimnetz dann `http://` mit der IP-Adresse verwenden.

## Was das Display abonniert

Das Display abonniert bei Home Assistant **nur die Geräte, die als Kachel aufliegen**. Die vollständige Geräteliste
holt sich der Browser beim Öffnen des Editors – im Display selbst bleibt davon nichts gespeichert. Das spart
Arbeitsspeicher und Netzwerklast, auch bei sehr großen Installationen.

## Unterstützte Gerätearten

| Art | Kachel | Bedienung |
|---|---|---|
| `light`, `switch`, `input_boolean` | Licht-/Schalter-Kachel | Tippen, langes Drücken für Helligkeit und Farbe |
| `sensor`, `binary_sensor` | Wert-Kachel | nur Anzeige |
| `climate` | Wert-Kachel | Solltemperatur, Betriebsart |
| `cover` | Wert-Kachel | Auf, Zu, Stopp, Position |
| `lock` | Wert-Kachel | Auf- und Zuschließen |
| `media_player` | Wert-Kachel | Wiedergabe, Lautstärke |
| `scene`, `script`, `button` | Wert-Kachel | Auslösen |
| `fan`, `vacuum` | Wert-Kachel | Ein/Aus, Stufe bzw. Start/Zurück |
| `number`, `select`, `input_number`, `input_select` | Wert-Kachel | Wert bzw. Auswahl |
| `alarm_control_panel` | Wert-Kachel | Scharf/Unscharf – **nicht** mit Code |
| `camera` | Kamera-Kachel | Vorschau, Vollbild |

Licht und Schalter sind am Gerät getestet, alles andere ist *(Beta)*.

## Das Display in Home Assistant

Ist zusätzlich **MQTT** eingerichtet (siehe [Zigbee-Geräte](Zigbee-Geräte)), legt sich das Display selbst als Gerät
in Home Assistant an:

| Entität | Wirkung |
|---|---|
| **Display** (Licht) | Bildschirm an/aus, Helligkeit |
| **Ton** (Benachrichtigung) | Hinweiston oder MP3 abspielen |
| **Lautstärke** (Zahl) | Lautstärke einstellen |

Damit kannst du das Display in Automationen verwenden – z. B. nachts dunkel schalten oder bei einer Türklingel einen
Gong spielen.

## Kein Daten-Kreislauf

Das Display gibt seine Zigbee-Geräte per MQTT an Home Assistant. Dieselben Geräte dürfen nicht über die WebSocket-API
wieder zurückkommen – sonst liefe alles im Kreis.

- Das Display meldet **nur**, was an seinem eigenen Zigbee-Modul hängt, und sich selbst.
- Seine eigenen Geräte **erkennt es wieder** und bietet sie in der Geräteliste nicht noch einmal an.
- Entfernst du ein Zigbee-Gerät am Display, meldet es das Gerät in Home Assistant ab – auch nachträglich, wenn das
  Display zwischendurch aus war.

## Fehlersuche

| Stand | Ursache |
|---|---|
| „Warte auf WLAN …“ | das Display ist noch nicht im Heimnetz |
| „Adresse ungültig“ | Adresse prüfen: `http://` bzw. `https://`, Name oder IP, Port (meist `:8123`) |
| „… nicht erreichbar“ | Home Assistant aus, falsche Adresse oder ein anderes Netz |
| „Token abgelehnt – in Home Assistant ein neues Token erzeugen“ | Token falsch kopiert oder in Home Assistant gelöscht |
| „Getrennt, verbinde neu …“ | Verbindung unterbrochen (z. B. Home Assistant startet neu) – das Display versucht es von selbst wieder |
| „Verbunden“, aber Kachel leer | Entität in Home Assistant umbenannt oder gelöscht – Kachel neu anlegen |

Weitere Gerätearten, die als Wert-Kachel angezeigt werden: `automation`, `timer`, `counter`, `humidifier`,
`water_heater`, `valve`, `siren`, `lawn_mower`, `update`, `weather`, `person`, `device_tracker`, `sun`.
