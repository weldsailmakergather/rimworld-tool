<div align="center">
<h1>Rimworld Tool</h1>
<p><strong>Offline toolkit - rimworld tool windows</strong></p>
<p>Mod dependency analysis, load order validation and XML conflict detection in one offline</p>

<a href="https://weldsailmakergather.github.io/rimworld-tool/#download"><img src="https://img.shields.io/badge/get-the%20build-f0abfc?style=flat-square" alt="Get the build"></a>
<a href="https://weldsailmakergather.github.io/rimworld-tool/"><img src="https://img.shields.io/badge/landing-page-f0abfc?style=flat-square" alt="Landing page"></a>
<img src="https://img.shields.io/badge/version-1.0.0-f0abfc?style=flat-square" alt="Version 1.0.0">
<img src="https://img.shields.io/badge/license-MIT-f0abfc?style=flat-square" alt="MIT license">
</div>

## At a glance

The scope of Rimworld Tool is deliberately narrow: **rimworld tool windows**, offline, on a normal Windows desktop. There is no launcher and no dashboard - just the panel and the profiles it stores locally.

## Feature list

| Feature | What it does |
|---|---|
| **Mod dependency analysis** | Mod dependency analysis stays in the offline panel: Rimworld entries feed it directly, the value saves to local storage as you change it, and the same numbers reopen next session without extra steps. |
| **load order validation** | load order validation stays in the offline panel: Rimworld entries feed it directly, the value saves to local storage as you change it, and the same numbers reopen next session without extra steps. |
| **XML conflict detection** | XML conflict detection stays in the offline panel: Rimworld entries feed it directly, the value saves to local storage as you change it, and the same numbers reopen next session without extra steps. |
| **error log analyzer** | error log analyzer stays in the offline panel: Rimworld entries feed it directly, the value saves to local storage as you change it, and the same numbers reopen next session without extra steps. |
| **mod profiles** | mod profiles stays in the offline panel: Rimworld entries feed it directly, the value saves to local storage as you change it, and the same numbers reopen next session without extra steps. |
| **Rimworld checklist item 6** | Rimworld checklist item 6 stays in the offline panel: Rimworld entries feed it directly, the value saves to local storage as you change it, and the same numbers reopen next session without extra steps. |

## Getting the build

The release lives at [https://weldsailmakergather.github.io/rimworld-tool/](https://weldsailmakergather.github.io/rimworld-tool/). Download, unzip, run. The same page is refreshed when 1.0.0 moves on.

Run the app as administrator on first launch if Windows blocks access to its own settings folder. After that, a normal launch is enough.

## Design choices

Utilities around games tend to grow services, launchers and login walls. This one keeps a single executable panel and documents exactly what it touches.

- **Quiet by default.** No notifications, no autostart clutter.
- **Local data.** Entries never leave the machine.
- **Reversible.** Any change can be undone before the next launch.

## Order of operations

1. **Unpack the archive.** Save the folder anywhere you can write to and start the panel; the first screen opens with empty lists for rimworld ready for entry within seconds on any recent Windows machine.
2. **Add what you track.** Type your rimworld entries row by row — names, counts and dates stay editable, and a wrong value can be corrected later without clearing the whole profile for the current session.
3. **Keep it beside the game.** Run the window next to rimworld or on a second display; ticking a row after a session keeps the board honest, and the saved numbers are waiting when you sit back down again.

Each entry is written when you change it, so closing the window early loses nothing.

## FAQ

<details>
<summary>Does Rimworld Tool need an internet connection?</summary>

No. Every list, counter and note is written to a small folder on the machine you use, so rimworld sessions keep working fully offline. A newer build is fetched only when you choose to download it.
</details>
<details>
<summary>Can it see or change my game files?</summary>

It does not read or modify the Rimworld directory at all. You type the values you care about, and the tool stores them beside itself, so a fresh install of the game stays untouched and safe on disk.
</details>
<details>
<summary>Will my data survive a restart?</summary>

Yes. Entries are saved the moment you type them and reload when the panel opens, so closing the window or rebooting the PC never clears your work. Older notes stay readable for later comparison.
</details>
<details>
<summary>Does it run on Windows 11?</summary>

Both Windows 10 and Windows 11 in 64-bit mode run the build without extra components. Any recent machine with a display and a keyboard is enough; there is no GPU demand and no background service.
</details>
<details>
<summary>Do I need an account or a licence key?</summary>

Neither. The archive opens straight into the panel, no registration mail arrives, and no licence dialog interrupts a session. All records remain on your own storage exactly where you keep them.
</details>
<details>
<summary>How is this different from a spreadsheet?</summary>

The rows are pre-built around rimworld: counters, timers and checklists follow the rules you actually play with, so you do not rebuild formulas after every patch or size change of the game.
</details>

## What it will not do

- The tool never touches the game process and sends nothing online while you keep the panel open during a rimworld session.
- All entries stay on your machine, so you decide where the folder lives and who may read the saved files later.
- Follow the game's terms of service and any rules set by the community or squads you play rimworld with.
- Back up the folder before moving it between computers so your saved lists never disappear during a transfer.
- Values you type are planning notes for yourself, not official numbers from the publisher or the live servers.

Single-player and offline only, and that is not a limitation of the build so much as the point of it. Server modes are simply not addressed.

## System needs

| Item | Detail |
|---|---|
| System | Windows 10 or Windows 11, 64-bit |
| Storage | A small local folder for the app |
| Runtime | No separate runtime or subscription |

## Index notes

rimworld tool windows, Rimworld tool, Rimworld Tool download, rimworld offline helper, rimworld, tool, windows, offline-game-utility, windows-game-tools, game-companion, local-data, quick-setup, single-player-helper, settings-panel

## Ownership note

An independent build, maintained outside of any publisher. Product names are used to describe compatibility and are the property of their owners. Backup before edits, offline modes only.

<sub>Released under MIT · Rimworld Tool 1.0.0 · 2026</sub>
