🇩🇪 Deutsch · [🇬🇧 English](First-steps)

# Erste Schritte

Vom frisch aufgespielten Display bis zur ersten Kachel – in etwa zehn Minuten.

## 1. Ins Heimnetz bringen

Nach dem ersten Start zeigt das Display den Startbildschirm und danach die Karte **„Willkommen“** mit dem Namen und
dem Passwort seines Einrichtungs-WLANs.

1. Am Handy das WLAN **`open-simple-HA-XXXX`** wählen. Die Einrichtung öffnet sich von selbst; sonst
   **`http://4.3.2.1/`** im Browser aufrufen.
2. Das Zugangspasswort ab Werk ist **`panelsat`**. Beim ersten Öffnen **musst** du ein eigenes vergeben.
3. Unter **Einstellungen → Netzwerk** dein Heimnetz auswählen und das WLAN-Passwort eintragen.

Das Display verbindet sich mit dem Heimnetz und schließt sein eigenes WLAN wieder. Ab jetzt erreichst du es unter
**`http://open-simple-ha.local/`** oder über seine IP-Adresse (am Display: Zahnrad → Info).

> Das Heimnetz lässt sich auch direkt am Display eintragen: Zahnrad → Netzwerk.

## 2. Home Assistant verbinden

1. In Home Assistant unten links auf deinen Namen → **Sicherheit** → ganz unten **Langlebige Zugangs-Token** →
   „Token erstellen“. Das Token kopieren – Home Assistant zeigt es nur einmal.
2. Im Editor des Displays: **Einstellungen → Home Assistant**. Adresse eintragen (z. B. `http://192.168.1.10:8123`),
   Token einfügen, **„Speichern und verbinden“**.
3. Der Stand wechselt auf „verbunden“.

Mehr dazu: [Home Assistant verbinden](Home-Assistant-verbinden)

## 3. Die erste Kachel

1. Im Editor stehen links jetzt die Geräte aus Home Assistant.
2. Ein Gerät mit der Maus (oder dem Finger) auf das Panel in der Mitte ziehen.
3. Größe und Platz anpassen, oben **Speichern**.

Die Kachel erscheint sofort auf dem Display. Tippen schaltet, langes Drücken öffnet das Bedienfenster.

Mehr dazu: [Editor und Kacheln](Editor-und-Kacheln)

## 4. Wie es weitergeht

| Du willst … | Seite |
|---|---|
| Zigbee-Geräte direkt am Display betreiben | [Zigbee-Geräte](Zigbee-Geräte) |
| eine Kamera zeigen oder Töne abspielen | [Kameras und Ton](Kameras-und-Ton) |
| mit dem Display sprechen | [Sprachassistent](Sprachassistent) |
| Helligkeit, Ruhezustand, Kopfleiste einstellen | [Einstellungen](Einstellungen) |

## Wenn etwas nicht klappt

- **Die Einrichtungsseite öffnet sich nicht:** mobile Daten am Handy kurz ausschalten und `http://4.3.2.1/` von Hand
  aufrufen.
- **Passwort vergessen:** am Display Zahnrad → Netzwerk → Web-Passwort zurücksetzen.
- **`open-simple-ha.local` wird nicht gefunden:** die IP-Adresse verwenden (Zahnrad → Info).
- Weitere Antworten: [Häufige Fragen](Häufige-Fragen)
