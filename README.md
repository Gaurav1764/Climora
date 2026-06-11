# 🌤 Climora — Weather Intelligence

A beautiful, feature-rich weather web app powered by [OpenWeatherMap](https://openweathermap.org/) and [Open-Meteo](https://open-meteo.com/). Built as a single self-contained HTML file — no build tools, no dependencies, just open and go.

![Climora Preview](https://img.shields.io/badge/Status-Live-brightgreen?style=for-the-badge) ![HTML](https://img.shields.io/badge/HTML-5-E34F26?style=for-the-badge&logo=html5&logoColor=white) ![CSS](https://img.shields.io/badge/CSS-3-1572B6?style=for-the-badge&logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-ES2020-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black) ![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

---

## ✨ Features

| Feature | Description |
|---|---|
| 🌡 **Live Conditions** | Real-time temperature, humidity, wind, pressure & more |
| ⏱ **Hourly Forecast** | Animated SVG chart for the next 12 hours |
| 📅 **5-Day Forecast** | Day-by-day outlook with min/max temp bars |
| 🍃 **Air Quality (AQI)** | AQI index with pollutant breakdown (PM2.5, PM10, NO₂, O₃) |
| 🕶 **UV Index** | UV scale with exposure guidance |
| 💨 **Wind Compass** | Animated compass needle with Beaufort scale |
| 🌅 **Sunrise & Sunset** | Animated sun arc with daylight duration |
| 🌡 **Atmospheric Panel** | Humidity gauge, visibility bar, pressure trend, dew point |
| 🎯 **Activity Guide** | Suitability scores for running, cycling, hiking & more |
| 👔 **Outfit Tips** | AI-style clothing recommendations based on conditions |
| 🌙 **Moon Phase** | Accurate moon phase visualizer with moonrise/moonset |
| ⭐ **Favorites** | Save & quickly switch between cities (localStorage) |
| 📍 **GPS Location** | One-click "Use my location" via browser Geolocation API |
| 🔔 **Weather Alerts** | Auto banners for thunderstorms, heavy rain, UV extremes |
| 🔄 **Auto-Refresh** | Data refreshes automatically every 10 minutes |
| 📋 **Share** | Copy a weather summary to clipboard in one click |
| 🌍 **Animated Globe** | Canvas-rendered rotating globe on the landing page |
| 🎨 **Dynamic Sky** | Canvas background that changes colour with conditions |
| °C / °F | Toggle between Celsius and Fahrenheit at any time |

---

## 🚀 Quick Start

### Option A — Open directly in your browser
```
# Clone the repo
git clone https://github.com/YOUR_USERNAME/climora-weather.git

# Open the app
open "Weather app/weather.html"    # macOS
start "Weather app\weather.html"   # Windows
xdg-open "Weather app/weather.html" # Linux
```

### Option B — Serve locally (recommended for GPS to work)
```bash
# Python (built-in)
python -m http.server 8080

# Node.js (npx)
npx serve .

# Then open: http://localhost:8080/Weather%20app/weather.html
```

> **Note:** The browser Geolocation API requires either `localhost` or `https://` for the GPS button to work correctly.

---

## 🔑 API Key Setup

The app uses the **OpenWeatherMap** free-tier API. To use your own key:

1. Sign up at [openweathermap.org](https://openweathermap.org/api) (free)
2. Copy your API key from your account dashboard
3. Open `weather.html` and find line ~1748:
   ```js
   const API_KEY = 'YOUR_API_KEY_HERE';
   ```
4. Replace the placeholder with your key and save

> ⚠️ **Never commit a real API key to a public repository.** See [Security](#-security) below.

---

## 🔒 Security

The current file contains a **demo API key** for quick evaluation. For your own deployment:

- **Replace** `API_KEY` in `weather.html` with your own key.
- **Never push** API keys to public repositories.
- For a production deployment, proxy API requests through a backend server so the key is never exposed to the client.

Optionally, add a `.env`-style approach by moving the key to a configuration file that is listed in `.gitignore`:
```
# .gitignore already excludes:
config.js
.env
```

---

## 🏗 Project Structure

```
Weather app/
├── weather.html        # The entire application (HTML + CSS + JS)
├── README.md           # This file
├── LICENSE             # MIT License
├── CONTRIBUTING.md     # Contribution guidelines
└── .gitignore          # Git ignore rules
```

All CSS and JavaScript are embedded directly in `weather.html` for maximum portability — no build step required.

---

## 🌐 APIs Used

| API | Purpose | Pricing |
|---|---|---|
| [OpenWeatherMap](https://openweathermap.org/api) | Current weather, forecast, AQI, geocoding | Free tier (60 calls/min) |
| [Open-Meteo](https://open-meteo.com/) | UV index data | Completely free & open-source |

---

## 🖼 Screenshots

> _Add screenshots of the app here after deployment. Suggested names:_
> - `screenshots/landing.png` — landing page with globe
> - `screenshots/weather-card.png` — main weather hero card
> - `screenshots/dashboard.png` — full dashboard view

---

## 🤝 Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

## 🙏 Acknowledgements

- [OpenWeatherMap](https://openweathermap.org/) for their generous free API tier
- [Open-Meteo](https://open-meteo.com/) for open-source weather data
- [Google Fonts](https://fonts.google.com/) — Outfit & DM Serif Display typefaces
