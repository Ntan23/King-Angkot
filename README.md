# 👑 King Angkot 🚐

A simple **Angkot Simulator** game built in **Craftland Studio** with an open-lobby, drop-in/drop-out concept. Players can spawn their own angkot, choose routes, upgrade vehicles, and customize skins.

## 🚀 Key Features

* **Custom Driving System:** Owner-operated vehicle controller (`AngkotRideServer.fcg`) with custom movement (`TryMove`), road-grade sampling, curb step-guards, Auto GAS toggle, and synced engine audio.
* **Dual Route System (A & B):** Uses `VisibilityLayer` **14** and **15** with active-route collision filtering to prevent ghost walls from inactive route shelters.
* **Upgrades & Skins:** Speed and Max Passengers upgrades paired with a multi-page Angkot Skins selector.

## 🛠️ Tech Stack & Tools

* **Engine:** Craftland Studio
* **Scripting:** FCG / FCC (Craftland Script)
* **Version Control:** Git
* **AI Workflow:** Craftland MCP Codex Agent (scripts generated and fixed via prompts, guided by manual testing and iteration)

## 🎮 How to Play

1. Join the open lobby and spawn your angkot.
2. Start on **Route A** and drive between stops.
3. Drive along the route using steering/gas controls or toggle **Auto GAS**.
4. Upgrade your **Speed** / **Max Passengers** and customize your **Skins** as you earn coins.
5. Unlock **Route B** as you earn fame for each completed route.
