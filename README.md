# 🌊 ABYSS

**Ocean Atlas: live sea conditions and real species records, from sunlit shallows to 11 km trenches.**

ABYSS turns complex open ocean data into a clean, mobile-first atlas. Pick a region, dive through five depth zones, and see the species actually recorded there, alongside live sea temperature, waves and currents. It runs in your browser with no sign-up and no API keys.

[Screens](#-screens) · [Features](#-features) · [Run it](#-run-it-locally) · [Deploy](#-deploy-for-free) · [Structure](#-project-structure)

---

## 📱 Screens

### 🏠 Home
- Global ocean record from OBIS: total records, species, datasets and year range
- **Live Data Stream** that refreshes every 15 minutes, with a pause toggle
- Live conditions for the current region

### 🌊 Layers
Five depth zones, each with its light, temperature and the species recorded there in your region:

| Zone | Depth | Light |
|---|---|---|
| Epipelagic | 0 to 200 m | Sunlit |
| Mesopelagic | 200 to 1,000 m | Twilight |
| Bathypelagic | 1,000 to 4,000 m | No sunlight |
| Abyssopelagic | 4,000 to 6,000 m | Total darkness |
| Hadopelagic | 6,000 to 11,000 m | Total darkness |

Species lists come from OBIS records within ±3° of the region centre, filtered by depth.

### 🧭 Expeditions
- Survey regions around the world, from the Mariana Trench and the Great Barrier Reef to Monterey Bay and the Arctic Ocean, each with live conditions
- **Custom location:** survey any latitude and longitude, or use your own location; points on land snap to the nearest sea cell with marine data

### 📊 Data
- Compare every survey region side by side by sea temperature, waves, current and number of taxa
- Historical logs showing the period OBIS records span

### 🔎 Species
- Search any species by common or scientific name
- Species sheet with a Wikipedia description and photo, a world map of OBIS records and a depth histogram

---

## ✨ Features

- **Live data** from Open-Meteo Marine and OBIS on every load
- **Pull to refresh** and automatic refresh every 15 minutes
- **Offline aware:** if the connection drops, the last loaded data stays on screen
- **Mobile-first design**, with safe-area support and 44 px touch targets
- **Private:** no accounts, no tracking, no cookies
- **Single file:** the whole app lives in `index.html`

---

## 🚀 Run it locally

No build step and no dependencies.

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

Opening `index.html` directly also works. Serving over HTTP is recommended so "Use my location" works.

---

## 🌐 Deploy for free

The app is fully static, so any static host works.

**GitHub Pages**
1. Create a public repository and upload all files in this folder.
2. Go to **Settings → Pages**, choose *Deploy from a branch*, branch `main`, folder `/ (root)`.
3. The site goes live at `https://<username>.github.io/<repo-name>/`.

**Netlify or Cloudflare Pages:** drag and drop the folder, no settings needed.

---

## 🗂 Project structure

```
index.html    the whole app: layout, styles and script
hero.jpg      home screen image
turtle.jpg    sunlit zone image
jelly.jpg     deep zone image
```

To add a survey region, add an entry with `id`, `name`, `lat`, `lon` and `note` to the regions list in `index.html`.

**Tech stack:** HTML, CSS and vanilla JavaScript · SVG charts. No frameworks and no external libraries.

---

## 📚 Data sources

- [Open-Meteo Marine](https://open-meteo.com): sea temperature, waves and currents
- [OBIS](https://obis.org): Ocean Biodiversity Information System, species occurrence records
- [Wikipedia](https://www.wikipedia.org): species descriptions and photos (CC BY-SA)

> ⚠️ Species lists reflect where records exist, not every species that lives there. Marine forecasts are model data.
