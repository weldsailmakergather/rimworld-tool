<div align="center">
<h1>Rimworld Tool</h1>
<p><strong>Offline toolkit - rimworld tool windows</strong></p>
<p>Mod dependency analysis, load order validation and XML conflict detection in one offline</p>

<a href="https://weldsailmakergather.github.io/rimworld-tool/#download"><img src="https://img.shields.io/badge/get-the%20build-f0abfc?style=flat-square" alt="Get the build"></a>
<a href="https://weldsailmakergather.github.io/rimworld-tool/"><img src="https://img.shields.io/badge/landing-page-f0abfc?style=flat-square" alt="Landing page"></a>
<img src="https://img.shields.io/badge/version-1.0.0-f0abfc?style=flat-square" alt="Version 1.0.0">
<img src="https://img.shields.io/badge/license-MIT-f0abfc?style=flat-square" alt="MIT license">
</div>

<div align="center">
<a href="https://weldsailmakergather.github.io/rimworld-tool/"><img src="assets/hero.svg" alt="Rimworld Tool panel preview" width="920"></a>
</div>

## The short version

For **rimworld tool windows**, Rimworld Tool keeps everything in one panel on Windows. Nothing runs behind the game, and there is no cloud profile to sync. You set what you want, it writes a plain local file and stays out of the session.

## Capabilities

| Feature | What it does |
|---|---|
| **Mod dependency analysis** | The panel row for Mod dependency analysis keeps every Rimworld value on disk: add an entry, edit it later, and the change is written before you move on. |
| **load order validation** | Anything filed under load order validation stays tied to Rimworld — each row holds a value plus a short note, made for honest session-to-session comparison. |
| **XML conflict detection** | Use XML conflict detection without touching anything else: type a number or a name and the Rimworld board stores it on the spot, no extra dialogs. |
| **error log analyzer** | Entries collected for error log analyzer sort by date or name, so an old Rimworld run is easy to pull up and line up against the current one. |
| **mod profiles** | mod profiles stays inside the same panel and applies to the current offline profile. The value is saved locally, so the next session opens with the same setup and no extra steps. Values stay on the same screen. |
| **Saved profiles** | The data behind Saved profiles lives in a plain file inside the app folder, so your Rimworld notes survive a move to another PC. |

## First run

1. **Unpack the archive.** Save the folder anywhere you can write to and start the panel; the first screen opens with empty lists for Rimworld ready for entry within seconds on any recent Windows machine.
2. **Add what you track.** Type your Rimworld entries row by row — names, counts and dates stay editable, and a wrong value can be corrected later without clearing the whole profile for the current session.
3. **Keep it beside the game.** Run the window next to Rimworld or on a second display; ticking a row after a session keeps the board honest, and the saved numbers are waiting when you sit back down again.

After the third step the app is idle until you open it again. Saved values carry over to the next session.

## What is not here

Nothing here aims to replace a full modding suite. The point is the opposite: a narrow panel that does a handful of jobs and stays documented.

- **Reversible.** Any change can be undone before the next launch.
- **Readable state.** Every toggle shows its current value without a second window.
- **Local profiles.** Nothing to register, verify or pay for.

## Machine requirements

| Item | Detail |
|---|---|
| System | Windows 10 or Windows 11, 64-bit |
| Storage | A small local folder for the app |
| Runtime | No separate runtime or subscription |

## Scope and limits

- The tool never touches the game process and sends nothing online while you keep the panel open during a Rimworld session.
- All entries stay on your machine, so you decide where the folder lives and who may read the saved files later.
- Follow the game's terms of service and any rules set by the community or squads you play Rimworld with.
- Back up the folder before moving it between computers so your saved lists never disappear during a transfer.
- Values you type are planning notes for yourself, not official numbers from the publisher or the live servers.

Play it offline and in single-player. There is no code path that reaches other players or game servers.

## The current build

Everything ships from one address: [https://weldsailmakergather.github.io/rimworld-tool/](https://weldsailmakergather.github.io/rimworld-tool/). No mirror list, no installer wizard - the button there is the release for 1.0.0.

Windows may ask for elevation once, when the app writes its settings folder for the first time. Decline and it still runs, it just cannot save.

## Short answers

<details>
<summary>Does Rimworld Tool need an internet connection?</summary>

No. Every list, counter and note is written to a small folder on the machine you use, so Rimworld sessions keep working fully offline. A newer build is fetched only when you choose to download it.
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
<summary>How is this different from a spreadsheet?</summary>

The rows are pre-built around Rimworld: counters, timers and checklists follow the rules you actually play with, so you do not rebuild formulas after every patch or size change of the game.
</details>

## Fine print

Nobody from the game side runs this project. It names titles only to be findable; the marks stay with their owners. The tool is meant for local play, and your saves are worth backing up.

<sub>1.0.0 - 2026 - MIT licensed</sub>
