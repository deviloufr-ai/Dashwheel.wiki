# Languages and units

## Languages

English, French, German, Spanish, Italian, Portuguese, Dutch, Polish. Pick from **⋮ → Language** (independent of the unit's language). Spoken alerts and the AI mechanic can use their own language.

**Translating:** strings live in `app/src/main/res/values-<lang>/strings_<area>.xml`. `python tools/check_translations.py` checks every string exists in all languages with the same placeholders (CI fails otherwise).

## Units

Settings: km/h or mph, °C or °F, 12 h or 24 h clock, currency for fuel prices.
