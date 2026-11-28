🇩🇪 Deutsch · [🇬🇧 English](Editor-and-tiles)

# Editor und Kacheln

Der Editor läuft im Browser und wird vom Display selbst ausgeliefert: **`http://open-simple-ha.local/`**. Er
funktioniert auch am Handy (quer halten, dann wird das Panel größer).

## Aufbau des Editors

| Bereich | Inhalt |
|---|---|
| **Links: Geräte** | alle Geräte, die das Display kennt – aus Home Assistant und vom eigenen Zigbee-Modul; mit Suche |
| **Mitte: Panel** | die aktuelle Seite in Originalgröße (1024 × 600) |
| **Rechts: Eigenschaften** | Einstellungen der gewählten Kachel |
| **Oben** | Seiten, Raster, Rückgängig, Speichern, Einstellungen |

Änderungen wirken erst nach **Speichern** (Strg+S). **Rückgängig** mit Strg+Z.

## Kacheln anlegen und anordnen

- **Anlegen:** ein Gerät aus der Liste aufs Panel ziehen.
- **Verschieben:** Kachel ziehen. Das **Raster** (aus, 4, 8 oder 16 px) lässt Kacheln einrasten.
- **Größe:** am Rand der Kachel ziehen.
- **Auf eine andere Seite:** in den Eigenschaften unter „Seite“.
- **Löschen:** Kachel wählen → Entfernen.

## Kachel-Arten

### Licht und Schalter
Die Kachel zeigt die **echte Lichtfarbe** als Verlauf, die Helligkeit als Balken von unten.

- **Tippen** schaltet ein und aus.
- **Langes Drücken** öffnet Helligkeit, Farbtemperatur und Farbe.

### Wert-Kachel *(Beta)*
Für alles andere: Sensoren, Melder, Klima, Rollläden, Schlösser, Media Player, Szenen, Skripte, Lüfter, Staubsauger,
Alarmanlage, Zahlen, Auswahlfelder, Knöpfe.

- Die Kachel zeigt Symbol, Wert, Name und eine graue Unterzeile.
- **Antippen** öffnet ein Bedienfenster, das zur Geräteart passt – z. B. Solltemperatur beim Thermostat, Auf/Zu/Stopp
  beim Rollladen.

### Nur Symbol
In den Eigenschaften unter **Darstellung** einschalten. Die Kachel hat dann keinen Rahmen und keinen Text, nur das
Symbol.

- Das Symbol füllt die Kachel und wächst mit (ab 40 × 40 px).
- Die **Farbe zeigt den Zustand** (eingeschaltet = Bernstein bzw. die Lichtfarbe).
- Antippen und langes Drücken wie bei der normalen Kachel.
- Ideal auf einem **Grundriss als Hintergrundbild**: jedes Licht sitzt dort, wo es im Raum hängt.

### Kamera *(Beta)*
Siehe [Kameras und Ton](Kameras-und-Ton).

## Was die Kachel anzeigt

| Anzeige | Bedeutung |
|---|---|
| halb durchsichtig | Gerät nicht erreichbar |
| Wert in Rot | unter 15 % (z. B. Batterie) |
| farbiger Hintergrund von unten | Füllstand bzw. Helligkeit |

## Seiten und Hintergründe

- Bis zu **acht Seiten**. Am Display wechselst du über die Reiter in der Kopfleiste oder durch **Wischen**.
- Jede Seite kann ein eigenes **Hintergrundbild** haben (im Editor hochladen).
- Die **Kopfleiste** lässt sich auf „nur Einstellungs-Symbol“ umschalten – dann reichen Kacheln und Hintergrund bis
  ganz nach oben, und Punkte am unteren Rand zeigen die Seite. Siehe [Einstellungen](Einstellungen).

## Symbole

Jede Kachel hat ein Symbol. Zur Wahl stehen:

- die **eingebauten** Symbole (Phosphor Icons),
- **eigene PNG-Bilder** zum Hochladen,
- der **Symbolkatalog von Home Assistant** *(Beta)* über den Knopf **HA**: nach dem englischen Namen suchen (wie hinter
  `mdi:`), auswählen – das Symbol wird aufs Display geladen. Der Browser braucht dafür Internet.

Insgesamt passen bis zu **96 eigene Symbole** aufs Display.

## Live-Ansicht

Unter **`http://open-simple-ha.local/live`** siehst du das Display im Browser und kannst es von dort bedienen.

## Von unterwegs

Mit **Tailscale** *(Beta)* (Einstellungen → Netzwerk → Tailscale) tritt das Display deinem Tailnet bei. Der Editor ist
dann von überall unter der 100.x-Adresse des Displays erreichbar – ohne offenen Port am Router.
