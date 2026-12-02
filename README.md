# Atmosphere — Weather, reimagined

![Atmosphere Weather App project cover](./images/atmosphere-github-cover.svg)

A responsive, API-powered weather experience built with **HTML5, CSS3 and vanilla JavaScript**. Atmosphere presents current conditions in a polished, liquid-glass dashboard, with weather-aware animated visuals, accessible feedback and mobile-friendly layouts.

**[Live App](https://onid89.github.io/Weather-App/)** · **[Portfolio](https://www.dino-webservices.de/)**

> **Portfolio highlight:** REST API integration, asynchronous JavaScript, UI state/error handling, responsive CSS and data-driven visual feedback. The project is a frontend demonstration, not a production-hardened weather service.

## Features

- Search current conditions by city, with shortcuts for Berlin, Rome and Tokyo
- Weather-aware animated aura with daylight and nighttime palettes
- Weather Mood: short atmospheric descriptions informed by current conditions
- Temperature, feels-like temperature, humidity, wind, visibility and pressure
- Responsive layouts, accessible status messaging and reduced-motion support
- Live conditions powered by [WeatherAPI](https://www.weatherapi.com/)

## Engineering highlights

- **Async data flow:** city search → WeatherAPI request → data parsing → UI update
- **State and resilience:** loading, validation and error messages presented in the interface
- **Design system:** custom glassmorphism, animated atmosphere and conditions-driven palettes
- **Accessibility:** reduced-motion support and semantic status messages
- **Current scope:** live conditions, not a historical archive or full multi-day forecast engine

## Run locally

1. Clone this repository.
2. Open `index.html` in a browser.
3. Enter a city or use a shortcut.

> **API security:** The current demo uses a browser-side API key already present in the original project. Browser-side keys are publicly visible. Before production deployment, rotate that key and send weather requests through a server-side proxy with the new key stored as a server environment variable.

## Project files

- `index.html` — layout and semantic structure
- `style.css` — responsive interface, glass surfaces and animated weather aura
- `main.js` — API request, dynamic colors, city search and conditions
- `images/atmosphere-github-cover.svg` — GitHub project cover

## Portfolio

A dedicated 1536 × 508 portfolio cover is available separately for use on the portfolio website.
