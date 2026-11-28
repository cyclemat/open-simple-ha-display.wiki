🇩🇪 Deutsch · [🇬🇧 English](Voice-assistant)

# Sprachassistent *(Beta)*

Das Display hat ein eingebautes Mikrofon. Damit wird es zum Sprach-Satelliten für den Assistenten von Home Assistant
(„Assist“): Du sagst das Aufweckwort, stellst deine Frage, und die Antwort erscheint als Text auf dem Display – mit
Lautsprecher auch gesprochen.

## Was in Home Assistant eingerichtet sein muss

Das Display nimmt nur auf und spielt ab. Verstehen und Antworten übernimmt Home Assistant. Dort brauchst du unter
*Einstellungen → Sprachassistenten* eine Pipeline mit:

- einer **Spracherkennung** (z. B. Whisper, Home Assistant Cloud),
- einem **Gesprächsagenten** (der eingebaute reicht für Befehle wie „Schalte das Licht im Flur ein“),
- einer **Sprachausgabe** (z. B. Piper) – nur für die gesprochene Antwort,
- optional **openWakeWord** – nur, wenn Home Assistant das Aufweckwort erkennen soll.

## Einschalten

**Einstellungen → Home Assistant → Sprachassistent** → „Sprachassistent von Home Assistant verwenden“.

| Einstellung | Bedeutung |
|---|---|
| **Weg zu Home Assistant** | *Über das Zugangs-Token* – benutzt die bestehende Verbindung, nichts weiter nötig. *Als ESPHome-Sprach-Satellit* – braucht die [ESPHome-Schnittstelle](ESPHome-Schnittstelle). |
| **Aufweckwort** | *Am Display* – das Display erkennt das Wort selbst, es geht kein Ton hinaus, solange niemand das Wort sagt. *Aus Home Assistant* – das Display sendet laufend den Mikrofon-Ton, Home Assistant erkennt das Wort (openWakeWord). |
| **Wort am Display** | „Hi ESP“, „Alexa“, „Jarvis“ oder „Computer“ |
| **Mikrofon-Verstärkung** | so einstellen, dass der Pegel beim normalen Sprechen etwa **30–70 %** zeigt. Steht er auf 100 %, ist sie zu hoch. |
| **Aufweckwort – Strenge** | 0 = Vorgabe des Modells, 1–5 = zunehmend streng. Höher stellen, wenn der Assistent von selbst anspringt (Fernseher, Gespräche); niedriger, wenn er auf das Wort nicht reagiert. |
| **Antwort vorlesen** | gesprochene Antwort über den Lautsprecher |
| **Jetzt zuhören** | startet sofort, ohne Aufweckwort – gut zum Testen |

Die Zeile **Stand** zeigt, was das Display gerade tut, und den Mikrofon-Pegel.

## Ablauf

| Zustand | Was passiert |
|---|---|
| **Bereit** | wartet auf das Aufweckwort |
| **hört zu** | nimmt deine Frage auf, bis du aufhörst zu sprechen |
| **denkt nach** | Home Assistant erkennt den Text und führt den Befehl aus |
| **Antwort** | der Text erscheint auf dem Display, mit „Antwort vorlesen“ auch gesprochen |

## Welches Aufweckwort?

Alle vier Wörter am Display sind **englische Modelle** von Espressif (WakeNet). „Alexa“ und „Computer“ werden auch
mit deutscher Aussprache meist erkannt. Deutsche Aufweckwörter gibt es am Display nicht – dafür „Aus Home Assistant“
wählen und dort ein passendes openWakeWord-Modell verwenden.

## Datenschutz

- **Aufweckwort am Display:** Der Ton bleibt im Display, bis das Wort erkannt ist. Erst dann geht deine Frage an
  dein Home Assistant.
- **Aufweckwort aus Home Assistant:** Das Display sendet den Mikrofon-Ton dauernd an dein Home Assistant.
- In beiden Fällen geht nichts an fremde Server – es sei denn, deine Pipeline in Home Assistant benutzt einen
  Cloud-Dienst.
- Der Sprachassistent ist **ab Werk aus**.

## Stand

| Funktion | Stand |
|---|---|
| Mikrofon → Spracherkennung → Antworttext (über das Zugangs-Token) | am Gerät getestet |
| Aufweckwort-Modell lädt, Display wartet auf das Wort | am Gerät gesehen |
| Aufweckwort gesprochen und erkannt | noch nicht bestätigt |
| gesprochene Antwort | noch nicht getestet (braucht Lautsprecher) |
| Aufweckwort aus Home Assistant, Weg über ESPHome | noch nicht getestet |

**Bekannte Grenzen:** Es gibt keine Echo-Unterdrückung – spielt das Display gerade Ton, kann es sich selbst hören.

## Fehlersuche

| Beobachtung | Abhilfe |
|---|---|
| Der Assistent springt von selbst an | „Strenge“ erhöhen |
| Er reagiert nicht auf das Wort | „Strenge“ senken, Verstärkung prüfen, mit „Jetzt zuhören“ testen, ob der Rest funktioniert |
| Home Assistant versteht Unsinn | Pegel prüfen: zu leise oder übersteuert; Sprache der Spracherkennung in der Pipeline prüfen |
| Keine gesprochene Antwort | Lautsprecher angeschlossen? Ton eingeschaltet? Sprachausgabe in der Pipeline eingerichtet? |
