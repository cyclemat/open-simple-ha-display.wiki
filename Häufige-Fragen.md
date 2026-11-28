🇩🇪 Deutsch · [🇬🇧 English](FAQ)

# Häufige Fragen

## Allgemein

**Brauche ich eine Integration oder HACS?**
Nein. Das Display meldet sich mit einem Zugangs-Token an Home Assistant an. Für Zigbee-Geräte des Displays kommt der
MQTT-Broker dazu, den es in Home Assistant als Add-on gibt.

**Welche Displays werden unterstützt?**
Getestet ist das Elecrow CrowPanel Advanced 7" (ESP32-P4), Platine V1.2. Die 9"- und 10,1"-Varianten sind ungetestet.

**Funktioniert es ohne Zigbee-Modul?**
Ja. Das Modul ist nur nötig, wenn Zigbee-Geräte direkt am Display hängen sollen. Zigbee-Geräte, die schon an Home
Assistant hängen (ZHA, Zigbee2MQTT), zeigt das Display wie jedes andere Gerät als Kachel.

**Kann ich Zigbee-Geräte am Display und gleichzeitig ZHA oder Zigbee2MQTT betreiben?**
Ja, das sind getrennte Netze. Ein Gerät kann aber immer nur in einem Netz sein. Lege die Netze auf verschiedene
Kanäle.

**Gibt es die Oberfläche auf Englisch?**
Ja, als eigene Firmware – im Flasher die Sprache wählen. Die englische Fassung ist noch nicht vollständig am Gerät
durchgesehen.

**Was bedeutet *(Beta)*?**
Eingebaut, aber noch nicht oder nur kurz an echter Hardware getestet.

## Einrichtung

**Ich komme nicht auf die Einrichtungsseite.**
Mit dem WLAN `open-simple-HA-XXXX` verbinden, mobile Daten am Handy ausschalten und `http://4.3.2.1/` aufrufen.

**Wie lautet das Passwort?**
Ab Werk `panelsat`. Beim ersten Öffnen musst du ein eigenes vergeben.

**Ich habe das Web-Passwort vergessen.**
Am Display: Zahnrad → Netzwerk → zurücksetzen. Oder über die serielle Konsole: `webpw`.

**`open-simple-ha.local` wird nicht gefunden.**
Manche Netze und Geräte lösen `.local`-Namen nicht auf. Die IP-Adresse verwenden (am Display: Zahnrad → Info).

**Das Display soll in ein anderes WLAN.**
Am Display: Zahnrad → Netzwerk → Heimnetz neu wählen.

## Home Assistant

**Der Stand zeigt „Token abgelehnt“.**
Das Token wurde falsch kopiert oder in Home Assistant gelöscht. Ein neues erstellen und eintragen.

**Mein Home Assistant läuft mit `https://` und selbst signiertem Zertifikat.**
Das nimmt das Display nicht an. Im Heimnetz `http://` mit der IP-Adresse verwenden.

**Eine Kachel bleibt leer oder zeigt „nicht erreichbar“.**
Die Entität wurde in Home Assistant umbenannt oder gelöscht, oder das Gerät ist dort selbst nicht erreichbar.

**Kann ich Alarmanlagen mit Code schalten?**
Nein, noch nicht.

**Die Kamera ruckelt.**
Das ist so gewollt: Es ist eine Bildfolge, kein Video. Die Kachel holt alle 10 Sekunden ein Bild.

## Zigbee

**Geräte reagieren verzögert – erst schnell, dann gar nicht, dann alles auf einmal.**
Der Zigbee-Kanal wird gestört, meist vom WLAN. **Einstellungen → Zigbee → Funk → „Kanäle messen“** und auf einen
stillen Kanal wechseln. Siehe [Zigbee-Funk und Fehlersuche](Zigbee-Funk-und-Fehlersuche).

**Ein Gerät lässt sich nicht anlernen.**
Näher ans Display gehen, das Gerät zurücksetzen und unter „Meldungen des Moduls“ zusehen. Steht dort gar kein
Beitrittsversuch, ist das Gerät nicht im Kopplungsmodus oder der Funk gestört.

**Das Modul hört kein einziges Gerät.**
Antenne prüfen: Sie muss am Modul aufgesteckt sein.

**Zigbee-Geräte erscheinen nicht in Home Assistant.**
MQTT prüfen: Läuft der Mosquitto-Broker, ist die MQTT-Integration eingerichtet, stimmen Adresse, Benutzer und
Passwort am Display?

**Nach dem Kanalwechsel fehlt ein Batteriegerät.**
Einmal betätigen. Hilft das nicht, neu anlernen.

**Muss ich nach einem Firmware-Update alle Geräte neu anlernen?**
Nein. „Nur Firmware (Update)“ behält das Netz und alle Geräte – beim Display wie beim Modul.

## Sprache und Ton

**Der Sprachassistent springt von selbst an.**
„Aufweckwort – Strenge“ erhöhen.

**Kann ich ein deutsches Aufweckwort verwenden?**
Am Display gibt es nur englische Modelle. Für ein deutsches Wort „Aufweckwort: Aus Home Assistant“ wählen und dort
openWakeWord einrichten.

**Ich höre nichts.**
Lautsprecher (4–8 Ω) angeschlossen? Unter Einstellungen → Ton „Ton einschalten“ gesetzt? Lautstärke prüfen.

## Wartung

**Wie aktualisiere ich?**
Über den Web-Flasher („Nur Firmware“) oder ohne Kabel im Editor unter Einstellungen → Info. Einstellungen bleiben.

**Wie setze ich alles zurück?**
Im Web-Flasher „Komplett (neu einrichten)“ aufspielen. Das löscht alle Einstellungen.

**Wie sichere ich meine Einstellungen?**
Einstellungen → Sicherung, auf die microSD-Karte. Das Zugangs-Token von Home Assistant ist nicht enthalten.

**Wo melde ich einen Fehler?**
Als [Issue auf GitHub](https://github.com/cyclemat/open-simple-ha-display/issues) – am besten mit den Angaben von
der Seite [Diagnose](Diagnose).
