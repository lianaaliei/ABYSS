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
