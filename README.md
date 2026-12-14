# 🏎️ 5City Speedometer

![Lua](https://img.shields.io/badge/Lua-2C2D72?style=flat-square&logo=lua&logoColor=white)
![FiveM](https://img.shields.io/badge/FiveM-F40552?style=flat-square&logo=fivem&logoColor=white)
![NUI](https://img.shields.io/badge/UI-HTML%20%2F%20SCSS%20%2F%20JS-7aa2f7?style=flat-square)

Vehicle speedometer HUD for **FiveM**, from the 5City server.
A lightweight Lua client reads the vehicle state (speed, fuel, RPM) and sends it to an NUI interface built with HTML, SCSS and JavaScript.

## ✨ Features

- Live speed display (mph; km/h conversion included in the code)
- Fuel level indicator
- **RPM-based fuel consumption** — the higher the engine revs, the faster the tank empties
- Shown only to the driver, hidden when on foot
- UI ready for turn signal, position light and high beam icons (SVG)
- Clean UI with the Roboto font

## 📁 Structure

```
5City-predkosciomierz/
├── __resource.lua
├── client.lua          # vehicle data → NUI messages, fuel consumption
└── ui/
    ├── index.html
    ├── style.scss / style.css
    ├── script.js
    ├── assets/         # SVG icons (indicators, lights, fuel)
    └── fonts/          # Roboto
```

## 📦 Installation

1. Copy the folder to your server's `resources` directory.
2. Add to `server.cfg`:
   ```cfg
   ensure 5City-predkosciomierz
   ```
3. Get into any vehicle — the speedometer appears at the bottom of the screen.

To change the look, edit `ui/style.scss` and compile it to `ui/style.css`.

## 🧩 Requirements

- [FiveM](https://fivem.net/) server (no framework required)

---

<sub>Part of the 5City script collection by [Patrixon](https://github.com/INFIINITY).</sub>
