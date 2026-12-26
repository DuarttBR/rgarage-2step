# Ryu Garage — 2Step V3

Two-step rev limiter and antilag for FiveM: exhaust flames, pops and bangs, launch
control standing and rolling, popcorn mode, all saved per plate and tuned from a
panel that opens in the car.

**[▶ Buy on Tebex](https://ryugarage.tebex.io/package/7228856)** · **[📺 Video](https://www.youtube.com/watch?v=ov5SLKaglmo)** · **[📺 Install video](https://www.youtube.com/watch?v=SiElOC6MwQ0)** · **[💬 Discord](https://discord.gg/WutjUKnpsa)** · **[🌐 Website](https://ryugarage.com)**

> This repository holds the **documentation only**. The resource itself is delivered
> through Tebex.

---

<p align="center">
  <img src="images/cover.jpg" alt="2Step V3" width="900">
</p>

## Video

<p align="center">
  <a href="https://www.youtube.com/watch?v=ov5SLKaglmo"><img src="images/video.jpg" alt="Watch the 2Step V3 video" width="900"></a>
</p>

## What it does

Hold the clutch, bounce off the limiter, and the exhaust answers. The player tunes the
intensity, the flame size, colour and brightness, the exhaust note, the launch control
and the rolling launch from a panel, and it all sticks to the plate.

## Features

### The bang

- **Four intensity levels**, each with its own cadence, flame size, chance and speed
  window. The fourth, **Popcorn**, fires bursts of 6 to 14 pops with a random gap
  between them, measured from a real capture, so it reads as an engine and not as a
  machine gun
- **Pop interval slider** per vehicle, from a calm 10 s down to half a second
- **Popcorn bursts** on deceleration, with their own chance slider
- **Silent mode** for flames with no sound, and **hide flames** for sound with no fire
- **12 antilag sounds** shipped in the resource, heard in the panel before you save
- **Gear pops**: on upshift, on downshift, on both or off
- **Wastegate**: its own tab, with 8 sounds

### Launch control

- **Standing launch**: handbrake and throttle, the engine holds at the RPM the player
  picked and the push on release follows that RPM. Leaving at 50% and at 90% are not
  the same launch
- **Rolling launch** for roll races: foot brake and throttle together while already
  moving, in third gear. The engine holds, the speed holds, and the boost fires on
  release, strongest at the start and fading back to stock by the end of the window.
  Two guards keep it from firing by accident: the gear window and a hold time
- Launch control has its **own flame size** and its own cadence per level
- A **ready badge** on screen that lights when the launch is armed, with a sound.
  The player drags it wherever they like

### Looks

- **30 flame colours** on a swatch grid, a **free RGB picker** with a brightness
  slider, plus flame size per vehicle
- **RGB mode**: a new colour on every bang, random, rainbow or your own list
- **Flame editor**: move, turn, mirror and add flames in game, for cars with no exhaust
  bones or with a modified exhaust. Each exhaust part keeps its own flames
- **Test before you save**: the panel shrinks aside, the car is locked in place, and
  you rev to watch the flame. Swap colours mid-test and they change instantly.
  Nothing is written until you hit Save, and nearby players see the colour you are
  testing
- **Compatibility mode** in its own section, for exhausts that will not take the
  custom colours

### The panel

- **3.0 design** with two densities the player flips in one click: **full** (1280x720,
  with the instrument cluster) and **compact** (880x540, controls only). The choice is
  remembered
- **Shift light** strip that sweeps on first open and shows the selected level
- Free **accent colour** and a **wallpaper picker** fed from `config.lua`, both saved
  per player. The panel is draggable and Escape closes it
- **Two looks, one panel**: `v3`, the Ryu Garage design, and `sport`, with an accent
  stripe, slanted buttons and square corners. Same features in both, picked in `config.lua`

### Ready kits
**Six kits on one button**: Street, Popcorn, Launch, RGB Show, Ice and Sunset. One click puts
the whole setup on the car, or saves it in a slot without touching the car. They live in
`presets.lua`, open for you to edit, remove or add.

### Presets and codes
- **Three slots per vehicle**, swapped in-game from a floating bar without opening the menu.
  The bar also toggles the antilag and the launch control, and the player places it where
  they want
- **Share codes** (`RG2-...`): every preset has a code. Paste it on another car, or on another
  server, see the summary and apply it

## Screenshots

The panel:

<p align="center">
  <img src="images/panel.jpg" alt="2Step panel" width="900">
</p>

Ready kits:

<p align="center">
  <img src="images/kits.jpg" alt="Ready kits" width="900">
</p>

Presets, with a code for each one:

<p align="center">
  <img src="images/presets.jpg" alt="Presets and share codes" width="900">
</p>

In game:

<p align="center">
  <img src="images/antilag.jpg" alt="Antilag flames in game" width="900">
</p>

<p align="center">
  <img src="images/flame-editor.jpg" alt="Flame editor in game" width="900">
</p>

## Install video

Four steps, about a minute:

<p align="center">
  <a href="https://www.youtube.com/watch?v=SiElOC6MwQ0"><img src="images/install-video.jpg" alt="How to install 2Step V3" width="900"></a>
</p>

## Requirements

- [`ox_lib`](https://github.com/overextended/ox_lib)
- [`oxmysql`](https://github.com/overextended/oxmysql)
- **MySQL 5.7+** or **MariaDB 10.2+**
- **OneSync** enabled on the server
- **GTA game build 1604 or newer** (`sv_enforceGameBuild`)

The table is created automatically on first start, and missing columns are added on
upgrade. `2step_sql.sql` is included for a manual import.

## Frameworks

| Framework | Guide |
|---|---|
| vRP, Creative Network, Creative V5 | [INSTALL_VRP.md](INSTALL_VRP.md) |
| VRPeX | [INSTALL_VRPEX.md](INSTALL_VRPEX.md) |
| QBCore | [INSTALL_QB.md](INSTALL_QB.md) |
| ESX | [INSTALL_ESX.md](INSTALL_ESX.md) |
| Standalone | `Config.Framework = "standalone"` — no permission checks |

A dedicated guide for **ESX + Quasar Inventory** ships with the resource
(`QUASAR.md`), covering the item being consumed on install.

## Built for a live server

- **Per-plate persistence** with a `fake_plate` alias — a cloned plate never loses the
  antilag installed on the original
- **Rate limited server-side**, with every write validated and the plate read from the
  entity rather than trusted from the client
- **Blank plates are refused**: a vehicle with no plate cannot be told apart from any
  other plateless vehicle, so the resource declines to save instead of silently sharing
  one row between every car on the server
- **Sound and flames synced** to everyone nearby through statebags
- **Handling always restored**: the launch boost backs up the values it touches and
  puts them back on release, on vehicle exit and on resource stop, never on another car
- Threads idle high and only tighten while the effect is running
- Plays along with the other Ryu Garage scripts: a rolling launch marks the vehicle
  so a brake-boost filter can leave the push alone

## Integration

```lua
exports['rgarage_2step']:OpenMenu()                     -- client
exports['rgarage_2step']:LoadOnSpawn(vehicle)           -- client, from your garage
exports['rgarage_2step']:SetBackfire(netId, state, sound, color)   -- server
exports['rgarage_2step']:SyncBackfireEffect(netId, exhaust, color, isTwoStep, hide, size)
```

## Languages

**Ten languages** — English, Portuguese (BR), Spanish, French, German, Italian,
Russian, Chinese, Japanese and Korean. They cover the panel, the
antilag levels, the launch control, notifications and every install step. Set
`Config.Language` and edit `Locales.lua` freely: it ships unencrypted.

## What is open

`config.lua`, `presets.lua`, `Locales.lua`, the SQL file, every framework bridge and the theme shell
ship unencrypted. Core logic and the 3.0 panel build are
escrow protected; what a buyer changes in the panel (accent, wallpapers, density,
language) is exposed through `config.lua`.

## Support

Found a bug or need help with the install? Open an issue in this repository.
