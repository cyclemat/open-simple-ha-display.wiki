🇩🇪 Deutsch · [🇬🇧 English](Zigbee-device-list)

# Zigbee-Geräteliste

Welche Zigbee-Geräte am Display funktionieren sollten – <!--zb:head-->**4635 Geräte von 483 Herstellern**<!--/zb:head-->.

**Nach Hersteller:**
<!--zb:nav-->
[A](Zigbee-Liste-A) ·
[B–D](Zigbee-Liste-B-D) ·
[E–G](Zigbee-Liste-E-G) ·
[H](Zigbee-Liste-H) ·
[I–K](Zigbee-Liste-I-K) ·
[L–M](Zigbee-Liste-L-M) ·
[N–O](Zigbee-Liste-N-O) ·
[P](Zigbee-Liste-P) ·
[Q–R](Zigbee-Liste-Q-R) ·
[S](Zigbee-Liste-S) ·
[T](Zigbee-Liste-T) ·
[U–Z](Zigbee-Liste-U-Z)
<!--/zb:nav-->

> 💡 Ein Gerät suchen: Seite des Herstellers öffnen und mit **Strg+F** nach der Modellbezeichnung suchen. Viele
> günstige Geräte stehen unter **Tuya** (Seite T), auch wenn ein anderer Name auf der Packung steht.

## ⚠️ Wie die Liste zu lesen ist

Die Liste ist **berechnet, nicht getestet**. Das Zigbee-Modul bringt die Gerätedatenbank von Zigbee2MQTT mit
(zigbee-herdsman-converters <!--zb:ver-->26.133.0<!--/zb:ver-->). Für jedes Gerät darin wurde geprüft, ob die Firmware des Moduls seine Werte
umsetzen kann. Am echten Gerät getestet sind bisher nur zwei.

<!--zb:status-->
| Zeichen | Bedeutung | Anzahl |
|---|---|---|
| ⭐ | **getestet** – läuft am echten Gerät | 2 |
| ✅ | **sollte funktionieren** – das Gerät wird erkannt, seine Hauptfunktion kann die Firmware umsetzen | 3826 |
| 🟡 | **Grundfunktionen** – wird erkannt, aber ein Teil fehlt wahrscheinlich (siehe unten) | 597 |
| ❔ | **fraglich** – wird erkannt, die Hauptfunktion ist aber (noch) nicht umgesetzt | 210 |
<!--/zb:status-->

**Ehrlich gesagt:** „✅ sollte funktionieren“ ist eine begründete Erwartung, keine Zusage. Wenn du ein Gerät
ausprobierst – ob es klappt oder nicht – freue ich mich über eine Rückmeldung als
[Issue](https://github.com/cyclemat/open-simple-ha-display/issues). Dann wird aus ✅ ein ⭐ oder der Fehler behoben.

## Getestet ⭐

| Hersteller | Modell | Gerät |
|---|---|---|
| Tuya | `TS011F_plug_1` | Steckdose mit Leistungsmessung (z. B. Zbeacon TS011F) – Schalten, Leistung, Spannung, Strom, Zähler |
| Moes | `ERS-10TZBVB-AA` | Taster (gemeldet als HOBEIAN ZG-101ZL) – Anlernen, Batterie, Tastendruck |

## Was die Firmware umsetzt

| Funktion | Werte |
|---|---|
| Schalten | Ein/Aus, auch mit mehreren Kanälen (Doppelschalter) |
| Licht | Helligkeit, Farbtemperatur, Farbe |
| Messen | Leistung, Spannung, Strom, Energiezähler |
| Sensoren | Temperatur, Luftfeuchte, Luftdruck, Helligkeit, Batterie |
| Melder | Bewegung/Präsenz, Tür-/Fensterkontakt, Wasser, Rauch, Gas, Kohlenmonoxid, Erschütterung, Sabotage |
| Rollläden | Position |
| Heizung | Ist-Temperatur, Soll-Temperatur |
| Taster | Tastendruck als Aktion (ein, aus, heller, dunkler, Szene …) |
| **Tuya-Geräte** | alle Werte über die Datenpunkt-Tabelle aus der Datenbank – auch Einstellungen |

## Wann ein Gerät 🟡 oder ❔ bekommt

- **🟡 Aqara / Xiaomi:** Die Standardwerte kommen an. Werte, die diese Geräte auf eigenem Weg melden (oft Batterie,
  Gerätetemperatur, Sonderfunktionen), fehlen wahrscheinlich.
- **🟡 Heizkörperthermostate ohne Tuya-Tabelle:** Temperaturen ja, Betriebsart und Zeitpläne wahrscheinlich nicht.
- **🟡 Geräte, deren Werte erst beim Anlernen feststehen:** Die Datenbank kennt sie nur ungefähr.
- **🟡 Luftgüte-Sensoren** (CO₂, Feinstaub, VOC): Temperatur und Feuchte ja, die Luftgüte-Werte wahrscheinlich nicht.
- **❔ Schlösser und Lüfter:** Die Hauptfunktion ist noch nicht umgesetzt.
- **❔ Geräte ohne bekannte Hauptfunktion:** Sirenen, Sondergeräte, reine Verstärker.

Einstellungen wie „Verhalten nach Stromausfall“ oder Lichteffekte sind bei Nicht-Tuya-Geräten meist nicht
einstellbar. Das ändert nichts an der Einstufung – die Hauptfunktion läuft trotzdem.

## Verteilung nach Art

<!--zb:kinds-->
| Art | Anzahl |
|---|---|
| Licht | 1757 |
| Schalter/Steckdose | 706 |
| Taster/Fernbedienung | 365 |
| Sensor | 336 |
| Steckdose/Schalter mit Messung | 294 |
| Heizung/Klima | 241 |
| Bewegung/Präsenz | 239 |
| Rollladen | 192 |
| Tür-/Fensterkontakt | 130 |
| Sonstiges | 96 |
| Rauch-/Gasmelder | 93 |
| Wassermelder | 69 |
| Schloss | 51 |
| Stromzähler | 49 |
| Erschütterung, Lüfter | 17 |
<!--/zb:kinds-->

## Die größten Hersteller

<!--zb:vendors-->Philips (607) · Tuya (449) · Aqara (176) · Innr (120) · IKEA (101) · Gledopto (92) · Heiman (82) · EFEKTA (76) · Schneider Electric (74) · Sunricher (72) · SONOFF (68) · Namron (63) · LEDVANCE (53) · Moes (51) · ADEO (50) · OSRAM (43) · HOBEIAN (42) · ShinaSystem (41) · ORVIBO (40) · Paulmann (37)<!--/zb:vendors-->

## Mein Gerät steht nicht in der Liste

Dann kennt es die Datenbank nicht. Es lässt sich trotzdem anlernen: Das Modul fragt das Gerät ab und setzt um, was
es über die Standardwege meldet. Ein/Aus, Helligkeit, Temperatur und Ähnliches funktionieren dann oft trotzdem.

## Quelle und Lizenz

Die Geräteangaben stammen aus [zigbee-herdsman-converters](https://github.com/Koenkk/zigbee-herdsman-converters)
(MIT-Lizenz), der Gerätedatenbank von [Zigbee2MQTT](https://www.zigbee2mqtt.io/supported-devices/). Die
Beschreibungen sind deshalb englisch. Die Einstufung ist eine eigene Auswertung für dieses Projekt.

**Siehe auch:** [Zigbee-Geräte](Zigbee-Geräte) · [Zigbee-Funk und Fehlersuche](Zigbee-Funk-und-Fehlersuche)
