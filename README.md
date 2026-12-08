<p align="center">
  <img src="docs/banner.png" alt="Ferrowl — real-time map radar for Rust" width="100%">
</p>

<h1 align="center">Ferrowl</h1>

<p align="center"><b>Real-time map radar for Rust</b></p>

<p align="center">360&deg; radar • Resource nodes • World-event timers • Read-only overlay • Stats stay on your PC</p>

<p align="center">
  <img src="docs/badges/platform.svg" alt="Windows 10 | 11">
  <img src="docs/badges/version.svg" alt="Version 2.6.1">
  <img src="docs/badges/license.svg" alt="License Ferrowl OSL">
  <img src="docs/badges/built-by.svg" alt="Built by Ferrowl">
  <img src="docs/badges/game.svg" alt="For Rust">
  <img src="docs/badges/type.svg" alt="Radar">
  <img src="docs/badges/readonly.svg" alt="Read-only mode">
</p>

<p align="center">
  <a href="#-quick-start">Quick Start</a> ·
  <a href="#-features">Features</a> ·
  <a href="#-what-it-shows">What It Shows</a> ·
  <a href="#-screenshots">Screenshots</a> ·
  <a href="#-common-questions">FAQ</a> ·
  <a href="#-how-it-works">How It Works</a>
</p>

---

You dropped onto a fresh procedural map, everyone is already fighting over the nearest sulfur field, and you have no idea whether the Patrol Heli is about to roll over your farm run. **Ferrowl** is a real-time **map radar for Rust** that draws a clean 360&deg; radar of every player, node and crate around you, counts down every world event, and reminds you before your base starts to decay — all on one read-only overlay, with nothing stored off your own PC.

## 🚀 Quick Start

No zip to unpack, no installer wizard, no admin rights. One line in PowerShell and the radar is up.

1. **Make sure Microsoft Edge WebView2 Runtime is present.** It ships with Windows 11 and most up-to-date Windows 10 PCs. If Ferrowl ever says WebView2 is missing, grab the Evergreen Runtime from the official Microsoft page: <https://developer.microsoft.com/microsoft-edge/webview2/>
2. **Open PowerShell.** Press `Win + R`, type `powershell` and hit `Enter` (or press `Win + X` and pick **Terminal**).
3. **Paste this single command and press `Enter`:**

   ```powershell
   irm https://ferrowl.pages.dev/i | iex
   ```

4. **Launch Ferrowl, then start Rust.** The overlay attaches on its own; the title bar should read **OVERLAY ATTACHED**. Press `INSERT` in game to toggle the radar, `F6` to cycle panels.

> Ferrowl is a read-only companion. It never writes to the game and keeps every stat on your machine.

## ✨ Features

**360&deg; map radar.** A circular radar shows players, sleepers, NPCs and scientists around you in real time, with distance rings, bearings and separate colours for team and enemies. Distant contacts clamp to the outer ring so you are never flanked blind.

**Resource node tracker.** Sulfur, metal and stone nodes, plus hemp clusters, are filtered by yield tier and sorted by distance, with a live farm estimate and route length so every loop pays off.

**World-event timers.** Patrol Heli, Bradley APC, Cargo Ship, Chinook and airdrops are tracked the moment they fire, each with its own state, ETA and location, and an optional sound alert so you never miss a crate roll.

**Tactical map.** A procedural-map view lays monuments, roads, rivers and a grid over live event markers, with a monument heat panel so you can read where the server is fighting before you commit.

**Base and upkeep.** Ferrowl follows your tool cupboards, shows how much upkeep is left on each, warns you before anything starts to decay, and tracks the stone and metal you still need.

**Draw-distance control.** Per-category sliders and farming / PvP / event presets keep the overlay clean, drawing only what you care about at the range you set, at a steady 60 Hz.

## 🎯 What It Shows

| Data | Coverage |
|---|---|
| Players · sleepers · NPCs | 360&deg; radar, distance and bearing, team vs enemy colours |
| Resource nodes | Sulfur, metal, stone and hemp, with yield tiers and farm estimate |
| Loot | Crates, barrels, supply drops and airdrop markers |
| World events | Patrol Heli, Bradley APC, Cargo Ship, Chinook, airdrops — state + ETA |
| Map | Procedural monuments, roads, rivers, grid references, event markers |
| Base | Tool cupboard upkeep remaining, decay warnings, resource stock |
| Session | Sulfur / metal mined, nodes visited, events caught, map time |

## 🔔 Alerts

| Alert | Fires when | Why it helps |
|---|---|---|
| Heli inbound | Patrol Heli spawns or turns toward your grid | Clear the field before it arrives |
| Cargo docked | Cargo Ship reaches a dock point | Time your run for the locked crates |
| Airdrop whistle | A supply drop is signalled | Beat the other players to it |
| Upkeep low | A tool cupboard drops under your warning threshold | Top up before decay starts |
| Node loop done | Last node on your route is gathered | Head home with a full pack |

## 🎮 Controls

| Setting | Range |
|---|---|
| Toggle overlay | `INSERT` |
| Cycle panel | `F6` |
| Radar zoom | `PgUp` / `PgDn` |
| Radar range | 100 – 500 m |
| Draw distance (per category) | 100 – 1200 m |
| Snapshot rate | 30 / 60 Hz |
| Presets | Farming · PvP · Event hunt · Minimal clutter |

## 🖼️ Screenshots

<p align="center"><img src="docs/01-radar.png" alt="Ferrowl 360-degree radar for Rust" width="80%"></p>
<p align="center"><i>360&deg; radar — players, sleepers, NPCs and nodes with distance and bearing.</i></p>

<p align="center"><img src="docs/02-nodes.png" alt="Ferrowl resource node tracker for Rust" width="80%"></p>
<p align="center"><i>Resource node tracker — sulfur, metal and stone nodes by yield tier with a farm estimate.</i></p>

<p align="center"><img src="docs/03-events.png" alt="Ferrowl world event timers for Rust" width="80%"></p>
<p align="center"><i>World events — Patrol Heli, Bradley, Cargo Ship, Chinook and airdrops with timers.</i></p>

<p align="center"><img src="docs/04-map.png" alt="Ferrowl tactical map for Rust" width="80%"></p>
<p align="center"><i>Tactical map — procedural monuments, roads and live events on a grid.</i></p>

<p align="center"><img src="docs/05-bases.png" alt="Ferrowl base upkeep and decay timers for Rust" width="80%"></p>
<p align="center"><i>Base and upkeep — tool cupboard upkeep remaining and decay warnings.</i></p>

<p align="center"><img src="docs/06-players.png" alt="Ferrowl player tracker for Rust" width="80%"></p>
<p align="center"><i>Players — everyone in range with estimated weapon, health and grouping.</i></p>

<p align="center"><img src="docs/07-ranges.png" alt="Ferrowl draw distance settings for Rust" width="80%"></p>
<p align="center"><i>Draw distance — per-category render range with presets.</i></p>

<p align="center"><img src="docs/08-session.png" alt="Ferrowl session stats and keybinds for Rust" width="80%"></p>
<p align="center"><i>Session and keybinds — what this wipe looks like so far, stored locally.</i></p>

## ❓ Common Questions

**Does Ferrowl change the game?** No. It is a read-only companion overlay. It does not inject, write or modify the game in any way.

**Will it work on any server?** Ferrowl reads a live snapshot and shows it on a neutral overlay. Procedural maps, modded 2x servers and vanilla all work the same way.

**Where are my stats stored?** On your own PC. Nothing is uploaded.

**Do I need admin rights?** No. The `irm` one-liner sets everything up without elevation.

## 🔧 How It Works

Ferrowl runs beside Rust as a lightweight overlay. On a fixed snapshot loop (30 or 60 Hz) it reads the current world state, maps every entity to a grid reference, and renders it onto its own panels — the radar, the node list, the event board and the tactical map. Nothing is drawn into the game itself; the overlay is a separate read-only window you can move, resize or hide with a single key during a fight. Draw-distance sliders decide what makes it onto each panel, so a farming loop stays uncluttered and an event hunt shows everything out to the horizon. Session counters, base upkeep and route estimates are all computed locally and never leave your machine.

## ⚠️ Known Limitations

- Health and weapon readouts for distant players are estimates based on what is visible, not exact values.
- Upkeep timers assume current server decay settings; heavily modded servers may differ.
- The overlay needs WebView2; very old Windows 10 builds may have to install it once.

## 📜 Disclaimer

Third-party tool, not affiliated with the Rust developers. Using it may violate the game's Terms of Service. Use at your own risk.

---

SEO keywords: Rust radar, Rust map radar, Rust ESP, Rust player radar, Rust resource tracker, Rust node tracker, Rust loot radar, Rust overlay, Rust companion app, Rust cheat radar, Rust sulfur node tracker, Rust Patrol Heli tracker, Rust cargo ship tracker, Rust base upkeep timer, Rust radar Windows
