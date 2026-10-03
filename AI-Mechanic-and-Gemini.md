# AI mechanic and Gemini

![AI mechanic](https://raw.githubusercontent.com/deviloufr-ai/Dashwheel/main/docs/screenshots/03_ai_mechanic.jpg)

Dashwheel uses **Google Gemini** (a free API key from Google AI Studio works). Set it in **⋮ → AI mechanic**. On the free tier Google may use the requests to improve its models outside the EU / UK / Switzerland, so Dashwheel sends no personal data: only fault codes, readings and the car model.

## AI mechanic

- When the OBD adapter connects, Dashwheel **scans fault codes by itself**.
- Each code is explained in plain words: severity (*OK* / *soon* / *stop*), meaning, symptoms, causes, what to check first, repair steps, rough cost, whether it's DIY, and whether you can keep driving.
- New codes are **spoken** once; answers are cached per car and language.
- **Ask a question** by voice from a code's detail sheet; the answer is spoken and shown.
- Offline rules speak on their own: coolant ≥ 110 °C, low battery while running or parked.

**Status:** car-tested (codes and explanations); voice question not yet tried with the unit's microphone.

## Start-up briefing

At the first start after a break of 30+ minutes: a greeting, weather (and ice), fuel range, new faults, servicing due, the next calendar event. It speaks exceptions only. Switch in the AI settings.

## Car specs

Settings → Car: give your car's make, model, engine and year and the AI fills in oil, tyres, battery and the service plan. This feeds [[Car Care and Servicing]].

## Gemini Live

- **⋮ → Gemini Live**, a bar button, or a steering-wheel button opens Gemini Live in a side panel over the dashboard; a call or reverse gear closes it. It opens the **Gemini app's** Live mode, which only a root shell can start (see [[Root and PMPatch3]]).
- **Gemini that knows the car** (Settings → Alerts → Gemini): Dashwheel's own voice assistant over the Gemini Live API. It sees every live reading and can switch dashboards, open apps, start navigation, set the volume and run wheel actions. Needs your API key, no root. **Status:** not yet tested in the car.
