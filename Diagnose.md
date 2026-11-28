🇩🇪 Deutsch · [🇬🇧 English](Diagnostics)

# Diagnose

Das Display schreibt **kein Dauer-Log**. Diagnose läuft nur, wenn du sie anforderst – über die serielle Konsole oder
das Debug-Log.

## Serielle Konsole

Das Display per USB-C an den PC anschließen und ein Terminal mit **115200 Baud** öffnen (z. B. der serielle Monitor
von PlatformIO oder PuTTY). Befehl eintippen, Eingabetaste.

> Beim Öffnen des Anschlusses **DTR und RTS ausgeschaltet** lassen – sonst startet das Display neu.

### Allgemein

| Befehl | Wirkung |
|---|---|
| `help` | zeigt alle Befehle |
| `debug` | Überblick: Firmware, Netzwerk, Speicher, Verbindungen |
| `tasks` | laufende Aufgaben und ihr Speicher |
| `webpw` | Web-Passwort zurücksetzen |
| `reboot` | Display neu starten |

### Zigbee

| Befehl | Wirkung |
|---|---|
| `zb` | Stand des Moduls, alle Geräte mit Werten, Meldungen (`log`) |
| `zb list` | Geräteliste |
| `zb permit 180` | Anlernen für 180 Sekunden öffnen (`zb permit 0` schließt) |
| `zb refresh` | Zustand aller Geräte neu abfragen |
| `zb nb` | Empfang je Gerät (RSSI, LQI, zuletzt gehört), Fehlerzähler |
| `zb scan` | Funkpegel aller Kanäle |
| `zb channel 20` | Kanal wechseln (ohne Zahl: anzeigen) |
| `zb txpower 20` | Sendeleistung in dBm |
| `zb poll 60` | Messwerte alle 60 s abfragen (`0` = aus) |
| `zb setup` | Geräte neu einrichten |
| `zb reboot` | Funkmodul neu starten |
| `zb trace on` / `off` | jeden Schaltbefehl und jede Rückmeldung mit Zeit mitschreiben |
| `zb diag on` / `off` | jede eingehende Funknachricht ins Protokoll des Moduls schreiben |
| `zb raw {"c":"info"}` | einen Befehl direkt ans Modul schicken |

Die Ergebnisse von `nb`, `scan`, `channel` usw. erscheinen nicht sofort, sondern stehen danach unter `zb` im
Abschnitt `log`.

### Sprache und ESPHome

| Befehl | Wirkung |
|---|---|
| `voice` | Stand des Sprachassistenten, Mikrofon-Pegel |
| `voice go` | sofort zuhören, ohne Aufweckwort |
| `esph` | Stand der ESPHome-Schnittstelle, verbundene Gegenstelle |

## Bildschirmfoto

Das Display kann seinen Bildschirm über USB als Bild ausgeben. Auf dem PC:

```
python tools/shot.py COM5 bild.png          # halbe Auflösung (512 × 300), etwa 30 Sekunden
python tools/shot.py COM5 bild.png full     # volle Auflösung (1024 × 600), etwa 2 Minuten
```

`COM5` durch deinen Anschluss ersetzen. Braucht Python mit `pyserial`.

## Debug-Log

Für Fehler, die sich nicht am Kabel nachstellen lassen:

1. **Einstellungen → Info → Fehlersuche (Debug-Log)** einschalten.
2. Mit SD-Karte schreibt das Display nach `panel/logs/`, ohne Karte nur in den Arbeitsspeicher.
3. Im Editor lässt sich das Log ansehen und herunterladen.
4. Danach wieder **ausschalten**.

## Zigbee-Modul direkt

Das Funkmodul hat eine eigene USB-C-Buchse. Darüber spricht es dieselben Befehle als JSON-Zeilen, z. B.
`{"c":"info"}`, `{"c":"nb"}`, `{"c":"scan"}`. Das ist nur nötig, wenn das Display nicht am PC hängt.

> Auch hier den Anschluss **ohne DTR/RTS** öffnen.

## Was du bei einer Fehlermeldung mitschicken solltest

- Firmware-Version (Einstellungen → Info) von Display und Zigbee-Modul
- die Ausgabe von `debug`
- bei Zigbee: die Ausgabe von `zb` nach `zb nb` und `zb scan`
- was du getan hast und was du erwartet hättest

Fehler bitte als [Issue](https://github.com/cyclemat/open-simple-ha-display/issues) melden.
**Vorher Passwörter, Token und Adressen aus den Ausgaben entfernen.**
