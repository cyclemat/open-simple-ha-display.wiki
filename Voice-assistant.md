[🇩🇪 Deutsch](Sprachassistent) · 🇬🇧 English

# Voice assistant *(beta)*

The display has a built-in microphone. That turns it into a voice satellite for Home Assistant's assistant
(“Assist”): you say the wake word, ask your question, and the reply appears as text on the display – and spoken, if
a speaker is attached.

## What must be set up in Home Assistant

The display only records and plays back. Understanding and answering is done by Home Assistant. There you need a
pipeline under *Settings → Voice assistants* with:

- a **speech-to-text** engine (e.g. Whisper, Home Assistant Cloud),
- a **conversation agent** (the built-in one is enough for commands like “Turn on the hallway light”),
- a **text-to-speech** engine (e.g. Piper) – only for the spoken reply,
- optionally **openWakeWord** – only if Home Assistant should detect the wake word.

## Switching it on

**Settings → Home Assistant → Voice assistant** → “Use the Home Assistant voice assistant”.

| Setting | Meaning |
|---|---|
| **Route to Home Assistant** | *Via the access token* – uses the existing connection, nothing else needed. *As ESPHome voice satellite* – needs the [ESPHome interface](ESPHome-interface). |
| **Wake word** | *On the display* – the display detects the word itself; no audio leaves it as long as nobody says the word. *From Home Assistant* – the display continuously sends the microphone audio and Home Assistant detects the word (openWakeWord). |
| **Word on the display** | “Hi ESP”, “Alexa”, “Jarvis” or “Computer” |
| **Microphone gain** | set it so that the level shows about **30–70 %** when speaking normally. If it stays at 100 %, it is too high. |
| **Wake word – strictness** | 0 = the model's default, 1–5 = increasingly strict. Raise it if the assistant starts by itself (TV, conversations); lower it if it does not react to the word. |
| **Read the reply aloud** | spoken reply through the speaker |
| **Listen now** | starts immediately, without a wake word – handy for testing |

The **Status** line shows what the display is doing and the microphone level.

## Sequence

| State | What happens |
|---|---|
| **Ready** | waiting for the wake word |
| **listening** | records your question until you stop speaking |
| **thinking** | Home Assistant recognises the text and carries out the command |
| **Reply** | the text appears on the display, and is spoken if “Read the reply aloud” is on |

## Which wake word?

All four words on the display are **English models** by Espressif (WakeNet). There are no other languages on the
display – for a different wake word choose “From Home Assistant” and use a matching openWakeWord model there.

## Privacy

- **Wake word on the display:** the audio stays in the display until the word is detected. Only then does your
  question go to your Home Assistant.
- **Wake word from Home Assistant:** the display sends the microphone audio to your Home Assistant all the time.
- In both cases nothing goes to third-party servers – unless your pipeline in Home Assistant uses a cloud service.
- The voice assistant is **off by default**.

## Status

| Function | Status |
|---|---|
| microphone → speech-to-text → text reply (via the access token) | tested on the device |
| wake word model loads, display waits for the word | seen on the device |
| wake word spoken and detected | not yet confirmed |
| spoken reply | not yet tested (needs a speaker) |
| wake word from Home Assistant, route via ESPHome | not yet tested |

**Known limits:** there is no echo cancellation – while the display is playing audio it may hear itself.

## Troubleshooting

| Symptom | Remedy |
|---|---|
| The assistant starts by itself | raise “strictness” |
| It does not react to the word | lower “strictness”, check the gain, use “Listen now” to test whether the rest works |
| Home Assistant understands nonsense | check the level: too quiet or clipping; check the speech-to-text language in the pipeline |
| No spoken reply | speaker connected? sound enabled? text-to-speech set up in the pipeline? |
