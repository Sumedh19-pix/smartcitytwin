# SmartCityTwin

A smart city digital twin demo for Seawoods–Nerul (Navi Mumbai). It shows a 3D map view of the area with live-style city layers and an assistant that answers questions about the city.

The demo is one self-contained HTML file: `FINAL_EXHIBITION.html`. It was built for a final exhibition project.

## What is in this folder

- `FINAL_EXHIBITION.html` — the digital twin demo app (open it in a browser)
- `Seawoods_Nerul_Digital_Twin_Project_Report-1.pdf` — main project report
- `Smart City Digital Twin AI System.pdf` — concept and AI system notes
- `PROJECT FILE HAHA.pdf` — supporting project file
- `sources.pdf` — sources used in the report

## Run it

Open `FINAL_EXHIBITION.html` in a modern browser. It loads Tailwind, Mapbox GL JS and Font Awesome from CDNs, so it needs an internet connection.

### API keys

The demo has two optional keys near the top of its main `<script>` block:

- `mapboxgl.accessToken` — a Mapbox public access token, needed for the 3D map. Create one at https://account.mapbox.com/access-tokens/ and paste it in.
- `apiKey` in `callGeminiGenerativeBrain()` — an optional Google Gemini API key for the AI answers. Without it, the app uses its built-in local answer engine. Get one at https://aistudio.google.com/apikey.

Keys are not stored in this repo. Do not commit real keys.

## Tech

- Single HTML page with vanilla JavaScript
- Mapbox GL JS for the 3D map
- OpenStreetMap / Overpass data (cached samples were used during development)
- Google Gemini API (optional) with a local fallback engine
- Tailwind CSS (CDN)

Map data © OpenStreetMap contributors (ODbL).
