# Personal-healtcare-assis [README.md](https://github.com/user-attachments/files/28354523/README.md)
# Personalised Environmental Health Assistant (Paris) — High-Fidelity Prototype

## 1) What this prototype is
This project is a single-page web prototype that shows **live environmental conditions in Paris** (temperature, humidity, wind, and PM2.5 air quality) and translates them into **simple, readable advice** to support safer outdoor planning.

The interface supports:
- **Live refresh** (current conditions)
- **Short forecast advice** (Next 2H / Next 4H)
- **Voice playback** of the current advice (text-to-speech)

---

## 2) Files included
- `index.html` — UI layout and interactive controls (buttons + voice actions)
- `styles.css` — Visual styling (dark gradient UI, cards, responsive grid)
- `app.js` — Core logic: loads config, fetches APIs, generates advice, updates UI, voice
- `config.json` — Settings for APIs, city location, thresholds, and all advice messages

---

## 3) Page behaviour (index.html)
### `index.html` — Main dashboard
This page displays:
- **Current temperature** (with an icon + tag such as Hot / Cold / Mild / Rain likely / Snow risk)
- **Humidity**, **Wind**, and **Air quality (PM2.5)**
- A main **Advice** panel that changes based on user actions
- An **Updated timestamp** whenever new live data is loaded

### Buttons & actions
- **Refresh (Live)**  
  Fetches the latest weather + air quality and updates:
  temperature, humidity, wind speed, PM2.5, icon/tag, and advice.

- **Next 2H / Next 4H**  
  Uses the hourly forecast already loaded from the weather API and generates a short
  message using the forecast template in `config.json`.

- **Voice buttons**
  - Green dot: reads the current advice aloud using the browser’s `speechSynthesis`.
  - Red dot: stops speech playback.

### Status + retry behaviour
- While fetching live data, a **Loading…** status appears.
- If a request fails, an error message is shown and a **Retry** button becomes available.

---

## 4) How the advice logic works (app.js)
The advice is generated using thresholds from `config.json`:

### Temperature-based advice
- If `tempC >= tooHotC` → shows `messages.riskTooHot`
- If `tempC <= tooColdC` → shows `messages.riskTooCold`
- Otherwise → shows `messages.moderate`

### Extra warnings (added to the main advice)
Extra warning sentences are appended if:
- Humidity >= `highHumidityPercent`
- Wind >= `highWindKmh`
- PM2.5 >= `pm25HighUgM3`

### Weather icon/tag logic
The icon/tag is chosen using:
- Hourly precipitation probability (next hour) + thresholds:
  - If precip likely and temperature <= `snowTempC` → 🌨️ “Snow risk”
  - If precip likely → 🌧️ “Rain likely”
  - Else based on hot/cold/mild:
    - Hot → ☀️
    - Cold → 🥶
    - Mild → ⛅

### Forecast advice (Next 2H / Next 4H)
- Uses the hourly forecast arrays loaded from the weather API.
- Inserts forecast temperature into:
  `messages.forecast.template` using `{temp}`
- Adds umbrella/snow hints when precipitation is likely.

---

## 5) Running the prototype locally

### Option A (easiest): VS Code Live Server (recommended)
1. Install **VS Code**
2. Install the extension **Live Server**
3. Open the project folder in VS Code
4. Right-click `index.html` → **Open with Live Server**
5. The app opens in your browser (example: `http://127.0.0.1:5500/`)

Live Server is recommended because this project uses `fetch("config.json")`.
Opening `index.html` by double-clicking may block fetch requests in some browsers.

### Option B: Python local server
From the project folder, run:

```bash
python -m http.server 8000
