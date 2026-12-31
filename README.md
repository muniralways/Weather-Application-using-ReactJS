# Weather App — React

![Weather App overview](./overview.gif)

A clean React weather app that fetches real-time weather for any city from the **OpenWeatherMap API** and shows temperature, condition, humidity and wind speed.

**Live Demo:** [https://weather-app-by-sm.netlify.app/](https://weather-app-by-sm.netlify.app/)

## Overview

Weather App is a small React project built to practise API integration, asynchronous state handling and error states. Type a city name, press **Enter** or click **Search**, and the app requests current weather data in metric units and renders a simple weather card.

## Tech Stack

| Layer | Technology |
| --- | --- |
| UI | React 19, JSX |
| Data fetching | Fetch API + OpenWeatherMap Current Weather API |
| Styling | CSS3 |
| Tooling | Create React App (`react-scripts` 5), npm |
| Hosting | Netlify |

## Features

- Search current weather by city name (button click or **Enter** key)
- Shows city and country code
- Temperature in **°C**
- Weather condition (for example: Clear, Clouds, Rain)
- Humidity percentage and wind speed (m/s)
- User-friendly error messages for unknown cities and network failures
- Clean, centered card layout with a soft gradient background

## Dependencies

**npm packages** (from `package.json`):

- `react`, `react-dom` — UI library
- `react-scripts` — dev server and production build (Create React App)
- `web-vitals`, `@testing-library/*` — CRA defaults for performance and tests

**External service:**

- [OpenWeatherMap Current Weather API](https://openweathermap.org/current) — requires a free API key.

## Run Locally

**Prerequisites:** Node.js 18+, npm and a free OpenWeatherMap API key.

```bash
git clone https://github.com/muniralways/Weather-Application-using-ReactJS.git
cd Weather-Application-using-ReactJS
npm install
```

Open `src/Weather.jsx` and replace the `apiKey` value with your own OpenWeatherMap key:

```js
const apiKey = "YOUR_OPENWEATHER_API_KEY";
```

Then start the app:

```bash
npm start
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

**Production build:**

```bash
npm run build
```

The optimized build is written to `build/` and can be deployed to Netlify, Vercel or any static host.

> **Tip:** For a production app, keep the API key in an environment variable (for example `process.env.REACT_APP_WEATHER_API_KEY`) instead of hardcoding it in the source file.

## Project Structure

```
├── public/                # HTML template, manifest and robots.txt
├── src/
│   ├── Weather.jsx        # Search form, API request and weather card
│   ├── App.js             # Renders <Weather />
│   ├── index.js           # React entry point
│   ├── index.css          # Gradient background, card and form styles
│   └── App.css
├── overview.gif           # Demo preview
└── package.json
```

## Challenges & How I Solved Them

- **Three possible request outcomes:** success, unknown city, and network failure. The app keeps `data` and `error` as separate states; OpenWeatherMap returns `cod: "404"` for a city it cannot find, which shows *"City Not Found!"*, while exceptions from `fetch` show *"Something went wrong!"*.
- **Resetting the UI between searches:** a successful search clears the previous error, and a failed search clears stale weather data so the user never sees outdated results next to an error message.
- **Metric units:** requests use `units=metric`, so temperature is shown in °C and wind speed in m/s without client-side conversion.
- **Keyboard-friendly search:** an `onKeyDown` handler triggers the same search function when the user presses **Enter** in the input field.
- **Empty searches:** the fetch function returns early when the city field is empty, avoiding unnecessary API calls and quota usage.

## Why These Technologies?

- **React:** `useState` keeps the input, weather data and error message in sync, and the single `Weather` component keeps the project easy to read and extend.
- **Fetch API:** native to the browser, so no extra HTTP library (such as Axios) is needed for one request.
- **OpenWeatherMap API:** a widely used free weather API with a simple current-weather endpoint and metric support.
- **Create React App + Netlify:** quick setup and free static hosting for the live demo.

## Links

- **Live Demo:** https://weather-app-by-sm.netlify.app/
- **Repository:** https://github.com/muniralways/Weather-Application-using-ReactJS
- **OpenWeatherMap API:** https://openweathermap.org/api

## About the Author

**Shirajam Munir** — Full-Stack MERN Developer

- Portfolio: https://shirajam-munir.vercel.app/
- LinkedIn: https://www.linkedin.com/in/munirbd/
- GitHub: https://github.com/muniralways
- Email: mdmunir2026@gmail.com
