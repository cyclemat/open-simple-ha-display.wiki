🇩🇪 Deutsch · [🇬🇧 English](Zigbee-radio-and-troubleshooting)

# Zigbee-Funk und Fehlersuche

**Einstellungen → Zigbee → Funk** – am Display und im Editor. Alles hier wirkt sofort und wird im Modul gespeichert.

## Einstellungen

| Einstellung | Bedeutung |
|---|---|
| **Kanal** (11–26) | Funkkanal des Zigbee-Netzes. Beim Wechsel fordert das Modul alle Geräte auf, mit umzuziehen. |
| **Sendeleistung** | 20 dBm (voll) bis −24 dBm. Im Normalfall auf voll lassen. |
| **Messwerte abfragen** | Fragt Leistung, Spannung und Zähler ab, wenn ein Gerät sie nicht von selbst meldet: aus, alle 30 s, jede Minute, alle 2, 5 oder 10 Minuten. |

## Knöpfe

| Knopf | Wirkung |
|---|---|
| **Kanäle messen** | misst den Funkpegel auf allen 16 Kanälen (dauert einige Sekunden) |
| **Empfang prüfen** | zeigt je Gerät Empfangsstärke (RSSI), Verbindungsgüte (LQI) und wann es zuletzt gehört wurde |
| **Geräte neu einrichten** | wiederholt Binden und Melden bei allen Geräten |
| **Modul neu starten** | Neustart des Funkmoduls – Netz und Geräte bleiben erhalten |

Die Ergebnisse stehen unter **„Meldungen des Moduls“**.

Daneben laufen drei Zähler seit dem Start des Moduls: **Sendefehler / Netzfehler / nicht erreichbar**. Steigen sie im
Betrieb laufend, stimmt etwas mit dem Funk nicht.

## Den richtigen Kanal finden

Zigbee und WLAN teilen sich das **2,4-GHz-Band**. Ein WLAN-Kanal ist breit und überdeckt gleich mehrere
Zigbee-Kanäle. Sendet dein Router dort, wo dein Zigbee-Netz liegt, gehen Zigbee-Pakete verloren.

| WLAN-Kanal | überdeckt Zigbee-Kanal | ruhig daneben |
|---|---|---|
| 1 | 11–14 | 15 |
| 6 | 16–19 | 20 |
| 11 | 21–24 | 25, 26 |

**So gehst du vor:**

1. **„Kanäle messen“** drücken.
2. Unter „Meldungen des Moduls“ die Zeile „Pegel je Kanal“ lesen. Die Werte sind in dBm:
   - um **−110** → still
   - über etwa **−90** → belegt
3. Einen stillen Kanal wählen, der nicht direkt neben einem belegten liegt.
4. **Kanal** umstellen und die Rückfrage bestätigen. Nach etwa 15 Sekunden meldet das Modul „Kanal ist jetzt …“.

Beispiel aus dem Test – das Netz lag auf Kanal 17, mitten im WLAN:

```
Pegel je Kanal (dBm, eigener Kanal 17): 11:-109 12:-110 … 15:-110 16:-88 17:-71 18:-75 19:-103 20:-110 … 25:-110
```

Kanal 16 bis 18 sind belegt, alles andere ist still. Nach dem Wechsel auf Kanal 22 stieg die Verbindungsgüte der
Steckdose von 0–5 auf 51–66.

> ℹ️ Kanal 26 dürfen manche Geräte nur mit verringerter Leistung nutzen, einzelne gar nicht. Im Zweifel 15, 20 oder 25.

### Was beim Kanalwechsel passiert

- **Geräte am Stromnetz** (Steckdosen, Lampen) ziehen sofort mit.
- **Batteriegeräte** schlafen und erfahren den Wechsel erst beim nächsten Aufwachen. Einmal betätigen hilft meist.
  Findet ein Gerät das Netz nicht wieder, muss es neu angelernt werden.
- Das Modul behält den Kanal auch nach einem Neustart und nimmt ihn auch, wenn das Netz neu gebildet wird.

## Empfang beurteilen

„Empfang prüfen“ liefert je Gerät zwei Werte:

| Wert | gut | brauchbar | schlecht |
|---|---|---|---|
| **RSSI** (Empfangsstärke) | besser als −70 dBm | −70 bis −85 dBm | schlechter als −85 dBm |
| **LQI** (Verbindungsgüte, 0–255) | über 60 | 20–60 | unter 20 |

Ein schlechter LQI bei ordentlichem RSSI spricht für **Störungen** (anderer Kanal!), ein schlechter RSSI für
**Abstand, Wände oder die Antenne**.

## Fehlersuche

| Beobachtung | Ursache und Abhilfe |
|---|---|
| Schalten geht erst schnell, dann gar nicht, dann kommt alles auf einmal | Das Modul hört die Bestätigungen des Geräts nicht und wiederholt. Fast immer ein **gestörter Kanal** → Kanäle messen, wechseln. |
| Ein Gerät am Stromnetz reagiert gar nicht mehr, „seit … nichts gehört“ | Das Gerät hat sich aufgehängt. **10 Sekunden stromlos machen.** |
| Alle Kanäle zeigen um −118 dBm, kein Gerät wird gehört | Der Empfänger hört nichts: **Antenne** prüfen (aufgesteckt, Stecker eingerastet). |
| Batteriegerät fehlt nach einem Kanalwechsel | einmal betätigen; sonst neu anlernen |
| Gerät wird beim Anlernen nicht gefunden | näher ans Display, Gerät vorher zurücksetzen, Meldungen des Moduls beobachten – dort steht jeder Beitrittsschritt |
| „Modul antwortet nicht“ | Sitz des Moduls im Steckplatz prüfen, Display neu starten; Firmware des Moduls prüfen |
| Kanalwechsel meldet „hat nicht geklappt“ | Firmware des Moduls ist zu alt → [Modul aktualisieren](Installation#zigbee-modul) |
| Messwerte (Leistung) kommen nicht | „Messwerte abfragen“ einschalten; „Geräte neu einrichten“ |

### Wie das Display mit schnellem Schalten umgeht

Schaltbefehle gehen je Gerät **geordnet** hinaus: einer zur Zeit, und während einer unterwegs ist, zählt nur der
**letzte Wunsch**. Scheitert ein Befehl, wiederholt das Modul ihn bis zu zweimal. So kann ein altes „Ein“ nicht mehr
nach einem neueren „Aus“ ankommen.

Die Kachel zeigt nach dem Tippen sofort den gewünschten Zustand. Widerspricht eine verspätete Rückmeldung dem letzten
Befehl, verwirft das Display sie 10 Sekunden lang und fragt den echten Zustand nach.

## Netz neu bilden

**Einstellungen → Zigbee → „Netz neu bilden“** (nur am Display, mit Rückfrage): Das Modul vergisst alle Geräte und
bildet ein neues Netz auf dem eingestellten Kanal. **Alle Geräte müssen neu angelernt werden.** Nur nötig, wenn
nichts anderes hilft.

## Für die genaue Analyse

Über die serielle Konsole lässt sich mitschreiben, was im Funk passiert – siehe [Diagnose](Diagnose): `zb nb`,
`zb scan`, `zb trace on`, `zb diag on`.
