# AI mechanic and Gemini

![AI mechanic](https://raw.githubusercontent.com/deviloufr-ai/Dashwheel/main/docs/screenshots/03_ai_mechanic.jpg)

Dashwheel uses **Google Gemini** (a free API key from Google AI Studio works). Set it in **Settings → Car data → AI mechanic** (or Settings → Phone and screens → **Your API keys**, which lists every key you can bring, with where to get it and a QR code for the phone), where *Answers language* picks the language of its answers. There is no shared key: each driver uses a free key of their own.

**Answered by:** text and photo questions (fault codes, car specs, servicing, Advanced readings, sensor watch, photos) can go to **Gemini**, **Claude**, or an **OpenAI-compatible server** (OpenAI, Mistral, Groq, OpenRouter, Ollama, LM Studio), each with its own key. Spoken questions and the live assistant stay on Gemini, the only one that hears audio. The keys stay out of the setup backup. **Status:** new on 2026-12-02.
 On the free tier Google may use the requests to improve its models outside the EU / UK / Switzerland, so Dashwheel sends no personal data: only fault codes, readings and the car model.

## AI mechanic

- When the OBD adapter connects, Dashwheel **scans fault codes by itself**.
- Each code is explained in plain words: severity (*OK* / *soon* / *stop*), meaning, symptoms, causes, what to check first, repair steps, rough cost, whether it's DIY, and whether you can keep driving.
- New codes are **spoken** once, by name; answers are cached per car and language. A fault the car already reported only counts as new again after 3 days unseen or once the codes are erased, so the dashboard set to come up for a new fault doesn't jump back at every scan.
- **Ask a question** by voice from a code's detail sheet or Car problems; the answer is spoken and shown. On a Peugeot, Citroën or DS the AI also hears the warnings the car shows on its own dashboard, a bulb out included, not only the engine's codes.
- Offline rules speak on their own: coolant ≥ 110 °C, low battery while running or parked.

**Status:** car-tested (codes and explanations); voice question not yet tried with the unit's microphone.

## Sensor watch: a word before a fault code

Dashwheel learns what your car usually reads, drive after drive: the battery at rest, the charging voltage, the warm-up time, the coolant once warm, the idle speed and how often the particle filter cleans itself.

- When the last few drives drift away from the car's usual (a battery resting lower, an engine slow to warm up), the car says so once at the next start, before anything fails hard enough to store a fault code.
- One odd drive is not enough, and warm-up and battery are compared with drives in similar weather, so a cold morning is not taken for a fault.
- Settings → Car data → **Sensor watch** shows each reading's usual and lately. With a Gemini key the AI mechanic adds the likely causes; *Start again* relearns a reading once the part is replaced.
- The phone gets a notice too, and Dashwheel's Gemini knows what drifted.

**Status:** new on 2026-10-20, emulator only.

## Describe a dashboard

In the edit bar's **Share**, *Describe a dashboard* builds one from your words, typed or said: "motorway: speed limit, fuel to destination, music". Gemini picks the tiles and places them, and Dashwheel makes sure they fit the screen without overlapping, each at a size it stays readable at. You see it in the preview first: nothing changes until you tap *Replace*, and *Undo* is there after. While driving, ask Dashwheel's Gemini for a new dashboard; it shows to check as soon as the car stands. Needs a Gemini key. **Status:** new on 2026-10-20, emulator only.

## Ask about a photo (companion)

The companion's **Car** tab has *Ask about a photo*:

- **Warning light:** photograph a light lit on the dashboard and get what it is, how serious it is (keep driving, get it checked soon, stop when it is safe) and what to do, for your own car.
- **Service booklet:** photograph a page; the servicing lines read off it (intervals, stamped services with their date and mileage) come back to tick, and *Save to the car* fills the [servicing planner](Car-Care-and-Servicing#servicing-planner). An older stamp never puts a newer service back.

The car asks its own Gemini key, so the phone needs none, but it must be linked to the car. The photo goes through the car to Google's AI, then is deleted from the phone. **Status:** new on 2026-10-20, not yet tried on devices.

## Start-up briefing

At the first start after a break of 30+ minutes: a servicing appointment first, then weather (and ice), fuel range, new faults, servicing due, the next calendar event. It speaks exceptions only and no longer greets. Switch: Settings → Alerts → *Start-up briefing*.

## Car specs

Settings → Car → My car: give your car's make, model, engine and year and the AI fills in oil, tyres, battery and the service plan. This feeds [[Car Care and Servicing]].

## Gemini Live

- **⋮ → Gemini Live**, a bar button, or a steering-wheel button opens Gemini Live in a side panel over the dashboard; a call or reverse gear closes it. It opens the **Gemini app's** Live mode, which only a root shell can start (see [[Root and PMPatch3]]).
- **Gemini that knows the car** (Settings → Alerts → Gemini): Dashwheel's own voice assistant over the Gemini Live API. It sees every live reading and can switch dashboards, open apps, start navigation, set the volume and run wheel actions. You can talk over it and it stops at once; it answers as soon as you stop talking; the music pauses for the conversation and the car's other voices wait (except what can't wait). The microphone is brought up to a quiet driver's level and the assistant no longer answers its own echo. Needs your API key, no root. **Status:** not yet tested in the car.

### What the assistant can do for you (2026-10-10)

| Say | What happens |
|---|---|
| "Call Marie" | Calls a phone favourite or a recent caller through the linked phone, only after you said yes to the name; with several matches it asks which one |
| "Take me home", "take me to work" | Guides to your saved places, in every language of the app |
| "Add a fuel stop" | With Google Maps guiding, the cheapest station ahead is asked for as a stop on the way (check the map shows it); otherwise it offers to guide you there |
| "Find parking" | Guides to a car park near the destination |
| "Tell Marie I'm on my way" | Sends your arrival time through the phone, after you confirm |
| "Start the parking timer", "40 litres at 1.62" | Starts or stops the parking timer; logs a fill-up |

Nothing is dialled or sent in demo mode. **Status:** emulator-tested.
