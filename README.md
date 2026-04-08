# StormAI Michigan

**Live AI-powered weather intelligence for Michigan — real data, no API keys required.**

🔗 **[Open Live App →](https://www.perplexity.ai/computer/a/stormai-michigan-DPBmlUegRQmikFXf.kGIkg)**

---

## What It Does

A fully functional weather app that pulls **real-time data** from free public APIs and surfaces genuine AI model outputs alongside traditional NWP forecasts.

| Feature | Details |
|---------|---------|
| **Live current conditions** | Temperature, wind, gusts, humidity, pressure, visibility, cloud cover |
| **NWS active alerts** | Live Michigan weather alerts via api.weather.gov — flood/tornado/wind warnings |
| **AI Storm Risk Score** | 0–100 index computed from wind gusts, precip rate, pressure drop, weather severity |
| **48-hour forecast chart** | Tabbed: Temperature / Precipitation / Wind — powered by Chart.js |
| **24-hour hourly strip** | Scrollable hourly cards with weather icon, temp, PoP, wind, gusts |
| **AI vs NWP model comparison** | ECMWF AIFS (AI) vs ECMWF IFS, NOAA GFS, DWD ICON — 7-day side-by-side |
| **Model agreement indicator** | Flags forecast uncertainty when models diverge at Day 7 |
| **15-day outlook** | Scrollable daily cards with high/low, precip probability bar |
| **10 Michigan cities** | Detroit, Grand Rapids, Lansing, Ann Arbor, Traverse City, Kalamazoo, Flint, Saginaw, St. Joseph, Marquette |

---

## The AI Angle

This app uses **ECMWF AIFS** (Artificial Intelligence Forecast System) — a real operational AI model, not a simulation:

- Transformer-based deep learning model trained on 40+ years of ERA5 reanalysis data
- Has run operationally alongside ECMWF's physics-based IFS since 2024
- Available free via [Open-Meteo](https://open-meteo.com) (`models=ecmwf_aifs025`)

The model comparison panel shows AIFS output directly against three traditional NWP models. When they diverge at Day 7 by more than 5°F, the app flags elevated forecast uncertainty — the same signal that informs Michigan severe weather watch decisions.

---

## APIs Used

| API | Purpose | Cost |
|-----|---------|------|
| [Open-Meteo](https://open-meteo.com) | Weather data + 4 model forecasts | Free, no key |
| [NWS api.weather.gov](https://api.weather.gov) | Live Michigan alerts | Free, no key |

---

## Weather Models Compared

| Model | Type | Organization |
|-------|------|-------------|
| ECMWF AIFS | **AI (transformer)** | ECMWF |
| ECMWF IFS | Traditional NWP | ECMWF |
| NOAA GFS | Traditional NWP | NOAA / NCEP |
| DWD ICON | Traditional NWP | Deutscher Wetterdienst |

---

## Storm Risk Algorithm

Computed from four meteorological factors (max 100 pts):

| Factor | Max Points | Logic |
|--------|-----------|-------|
| Wind gusts | 30 | Scaled above 20 mph threshold |
| Precipitation (next 6h) | 25 | Scaled by accumulation rate |
| Surface pressure drop | 25 | Below 1013.25 hPa baseline |
| Weather code severity | 20 | WMO code bands (drizzle → thunderstorm) |

**Risk tiers:** Low (0–29) · Moderate (30–49) · Elevated (50–69) · Severe (70+)

---

## Tech Stack

- Vanilla HTML5 + CSS + JavaScript — zero frameworks, zero build tools
- [Chart.js 4.4](https://chartjs.org) via CDN for charts
- [Inter](https://fonts.google.com/specimen/Inter) + [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono) via Google Fonts
- Single-file deployment (`index.html`)

---

## Related

- [Can AI Predict the Storm?](https://github.com/Sathyasaisskr/ai-weather-visualization) — The companion investigative data visualization that benchmarks AI weather models with peer-reviewed data (GenCast, GraphCast, NVIDIA Earth-2)
