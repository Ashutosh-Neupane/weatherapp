# Weather App

A small React app that shows the current weather in Kathmandu, using the OpenWeatherMap API.

## Features

- Current temperature, conditions and icon
- Loading state while the request runs

## Stack

React 19, Vite, Axios

## Run it locally

You need Node.js 24 (see `.nvmrc`).

```bash
git clone https://github.com/Ashutosh-Neupane/weatherapp.git
cd weatherapp
npm install
cp .env.example .env   # then fill in the values
npm run dev
```

Open <http://localhost:5173>.

### Environment variables

| Name | Purpose |
|---|---|
| `VITE_OPENWEATHER_API_KEY` | OpenWeatherMap API key. Vite puts it in the browser bundle, so use a free key with no billing attached. |

## Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Start the dev server |
| `npm run build` | Build for production into `dist/` |
| `npm run preview` | Serve the production build |
| `npm run lint` | Run ESLint |

## Structure

```
src/
├── App.jsx      Fetches and shows the weather
├── main.jsx     Entry point
└── index.css
```
