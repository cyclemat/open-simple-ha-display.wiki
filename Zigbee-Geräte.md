🇩🇪 Deutsch · [🇬🇧 English](Zigbee-devices)

# Zigbee-Geräte

Mit dem Funkmodul **ESP32-H2** im Steckplatz auf der Rückseite ist das Display selbst ein Zigbee-Koordinator. Lampen,
Steckdosen, Taster und Sensoren hängen dann direkt am Display – ohne Zigbee2MQTT und ohne Zigbee-Stick.

## Voraussetzungen

- Das ESP32-H2-Modul von Elecrow steckt im Steckplatz des Displays.
- Die **Antenne ist am Modul aufgesteckt.**
- Das Modul hat die Firmware aus diesem Projekt (siehe [Installation](Installation#zigbee-modul)).
- **Einstellungen → Zigbee → „Zigbee-Modul verwenden“** ist eingeschaltet.

Unter „Funkmodul“ zeigt das Display den Stand: Modul gefunden, Netz bereit, Kanal und PAN-Kennung.

## Geräte anlernen

1. **Einstellungen → Zigbee → „Gerät anlernen“** – am Display oder im Editor. Das Netz ist **3 Minuten** offen.
2. Das Gerät in den **Kopplungsmodus** bringen:
   - Steckdosen und Taster: Taste lange halten, bis die LED schnell blinkt
   - Lampen: mehrmals hintereinander aus- und einschalten (je nach Hersteller 5–6 Mal)
   - Sensoren: kleine Taste oder Reset-Loch einige Sekunden drücken
3. Das Modul erkennt das Gerät, fragt es ab und richtet die Meldungen ein. Die einzelnen Schritte stehen unter
   **„Meldungen des Moduls“**.
4. Das Gerät erscheint in der Liste – im Editor auch in der Geräteliste links und lässt sich als Kachel aufs Panel
   ziehen.

Das Modul bringt die Gerätedatenbank von Zigbee2MQTT mit (mehrere tausend Geräte). Bekannte Geräte bekommen dadurch
von selbst die richtigen Werte und Einstellungen.

📋 **Welche Geräte funktionieren sollten:** [Zigbee-Geräteliste](Zigbee-Geräteliste)

## Ein Gerät verwalten

Gerät antippen bzw. im Editor die Knöpfe neben dem Gerät:

| Aktion | Wirkung |
|---|---|
| **Name** | eigener Name, wird im Modul gespeichert und erscheint so auch in Home Assistant |
| **Aktuelle Werte** | alles, was das Gerät meldet: Zustand, Leistung, Temperatur, Batterie … |
| **Einstellungen** | einstellbare Werte des Geräts (z. B. Verhalten nach Stromausfall); werden beim Öffnen vom Gerät geholt |
| **Entfernen** | das Gerät verlässt das Zigbee-Netz und wird in Home Assistant abgemeldet |

## In Home Assistant anzeigen

Die Zigbee-Geräte des Displays erscheinen über **MQTT** in Home Assistant.

1. In Home Assistant das Add-on **Mosquitto broker** installieren und starten.
2. Unter *Geräte & Dienste* die **MQTT-Integration** einrichten (Home Assistant schlägt das meist von selbst vor).
3. Einen Benutzer für das Display anlegen (in Home Assistant unter *Einstellungen → Personen → Benutzer*).
4. Im Editor des Displays: **Einstellungen → MQTT** → Adresse des Brokers (die von Home Assistant), Port `1883`,
   Benutzer und Passwort.

Danach erscheinen unter *Geräte & Dienste → MQTT*:

- jedes Zigbee-Gerät als eigenes Gerät – **Lampen und Steckdosen schaltbar**, alle Messwerte als Sensoren
- das **Display selbst** mit Helligkeit, Ton und Lautstärke

Die Geräte haben feste Kennungen. Es entstehen keine Doppelten, auch nicht nach einem Neustart oder Update.

### Was nicht geht

- **Einstellungen** eines Zigbee-Geräts lassen sich nur am Display bzw. im Editor ändern, nicht aus Home Assistant.
- **Taster-Aktionen** kommen in Home Assistant als einfacher Sensor an (`action`), nicht als Ereignis.

## Tipps für ein stabiles Netz

- **Geräte am Stromnetz** (Steckdosen, Lampen) leiten Funkpakete weiter und vergrößern die Reichweite.
  Batteriegeräte tun das nicht.
- Lampen, die am Lichtschalter stromlos gemacht werden, fehlen dem Netz als Weiterleiter.
- Die Antenne des Moduls nicht direkt hinter Metall verbauen.
- Reagiert etwas träge: zuerst den **Kanal** prüfen – siehe
  [Zigbee-Funk und Fehlersuche](Zigbee-Funk-und-Fehlersuche).
