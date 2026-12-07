<p align="center"><img src="docs/img/logo-animated.svg" width="220" alt="ORTS INDIA logo"></p>

<h1 align="center">ORTS INDIA</h1>

<p align="center"><b>An Indian Railways edition of Open Rails: drive real Indian routes with Indian signals, Indian nights and Indian monsoons.</b><br>
Night lighting &middot; rain and reflections &middot; true-scale track monitor &middot; crash recovery &middot; faster loading &middot; one-click updates<br>
<i>by Piscongentine &middot; Made in Bharat</i></p>

<p align="center">
  <a href="https://github.com/piscongentine/orts-india/releases/latest/download/ORTS-INDIA-Setup.exe"><img src="https://img.shields.io/badge/Download-Setup%20for%20Windows-FF9933?style=for-the-badge&logo=windows&logoColor=white" alt="Download ORTS INDIA for Windows"></a>
  <a href="https://github.com/piscongentine/orts-india-source"><img src="https://img.shields.io/badge/Source%20code-GPL--3.0-19D39A?style=for-the-badge&logo=github&logoColor=white" alt="Source code"></a>
  <a href="https://github.com/piscongentine/orts-india/releases/latest"><img src="https://img.shields.io/github/v/release/piscongentine/orts-india?style=for-the-badge&color=138808&label=latest" alt="Latest release"></a>
  <a href="https://github.com/piscongentine/orts-india/releases"><img src="https://img.shields.io/github/downloads/piscongentine/orts-india/total?style=for-the-badge&color=0A8CFF" alt="Downloads"></a>
</p>

<p align="center"><img src="docs/img/highlights.svg" width="900" alt="Realism, speed and memory, safe to install, night grey-out fixed, tools built in, custom windows"></p>

![Loading a route in ORTS INDIA](docs/img/loading.jpg)

---

## Download and install

<table>
<tr>
<td align="center" width="25%"><h3>1</h3>Download<br><b><a href="https://github.com/piscongentine/orts-india/releases/latest/download/ORTS-INDIA-Setup.exe">ORTS-INDIA-Setup.exe</a></b><br><sub>always the newest version</sub></td>
<td align="center" width="25%"><h3>2</h3>Run it<br><sub>no administrator rights needed; it checks your PC first</sub></td>
<td align="center" width="25%"><h3>3</h3>Add your content<br><sub>Content &rarr; the folder with your routes and trains, e.g. <code>C:\OR</code></sub></td>
<td align="center" width="25%"><h3>4</h3>Drive<br><sub>pick a route and a train, press <b>Start</b></sub></td>
</tr>
</table>

> **Already installed?** You never need the installer again. The launcher checks for new versions on every start and installs them with one click, however many versions you skipped. See [Updates](#updates).

| | Minimum | Recommended |
|---|---|---|
| **Windows** | 10 or 11, 64-bit | 11, 64-bit |
| **.NET Framework** | 4.8 (built into Windows 10/11) | 4.8 |
| **Memory** | 4 GB | 8 GB or more for big routes |
| **Graphics** | DirectX 11 graphics card | Dedicated GPU with a current driver |
| **Disk** | about 350 MB, plus your routes | SSD |

---

## Is it safe? Is there a virus in it?

> [!IMPORTANT]
> **Download ORTS INDIA only from this page** ([Releases](https://github.com/piscongentine/orts-india/releases)). Copies passed around on other sites, groups or drives are not ours and may have been changed.

- **No virus, no ads, no tracking.** ORTS INDIA is open source: every line of the program is published in the [source code repository](https://github.com/piscongentine/orts-india-source), so anyone can check what it does.
- **Every update is checked.** The in-app updater downloads only from this page and checks every file against its SHA-256 fingerprint before anything is replaced. If a single file doesn't match, nothing is installed, and your old version is backed up and can be put back.
- **Windows SmartScreen** may say "Windows protected your PC" the first time, because the installer is new and not signed with a paid certificate. Click **More info &rarr; Run anyway**. This is normal for small open-source projects.
- **Your files are never touched.** Routes, trains, saves and settings stay exactly where they are.

---

## What's inside

<table>
<tr><td width="50%" valign="top">

### Set for realism
Everything is in **Options &rarr; Realism**, each with a tick box:
- **Night lighting**: lit coaches, platforms whose lamps switch on one by one at dusk, signal light on the rails, long-range signal lamps, headlights.
- **Monsoon**: rain on the cab glass with wipers, wet ground with puddles and rings, **thunderstorms** (Alt+K lightning).
- **River reflections** of bridges, banks and passing trains.
- **Six photographed day skies** (or a new one each drive), drifting clouds, **light shafts** at sunrise and sunset.
- **Riding motion**: rail-joint knocks, hunting at speed, pantograph sparks, cab and passenger camera sway.

</td><td width="50%" valign="top">

### Fast loading and memory optimization
Everything is in **Options &rarr; Optimization**:
- **All CPU cores**: scenery, textures, signals and track speeds are read in parallel, starting as soon as the route is known.
- **Texture disk cache**: routes load faster the second time; choose its size and put it on any drive.
- **Memory caching**: the launcher reads your route and train into memory before you press Start.
- **Graphics profiles**: Default (fastest), Optimized, High.
- **High-performance graphics card** on laptops with two cards.

</td></tr>
<tr><td valign="top">

### Night grey-out, fixed
On many routes, scenery turned **flat grey a few minutes after dark**, because objects without a night texture lost their day texture too. ORTS INDIA keeps the day texture whenever a night one is missing, so stations, buildings and trees stay themselves all night.

### Crash recovery and saves
- If the game ever stops with an error, the launcher offers to **carry on from a few seconds before it**.
- **Saves always resume**: older saves are repaired automatically after an update by replaying the drive.

</td><td valign="top">

### Customised windows
| Key | Window |
|---|---|
| **F1** | Help, every key grouped (Locomotive, Brakes, Lights, Train, Cameras, Windows), searchable |
| **F4 / Shift+F4** | True-scale track monitor strip / compact next Halt, signal and speed |
| **F5 / Shift+F5** | Train Driving Info in an emerald glass window |
| **F6 / F7** | Clear platform, siding and train labels |
| **F10 / Ctrl+F10** | Timetable with scheduled, predicted and actual times / journey |

F1, F4, F5 and F10 can each be switched back to the standard Open Rails window in Options &rarr; Realism.

</td></tr>
</table>

### Additional tools
The launcher's **Tools** menu opens: [ORTS Consist Maker Utility](https://github.com/piscongentine/orts-consist-maker-utility), [Loco Tester](https://github.com/piscongentine/loco-tester-openrails), [Station Announcement Maker](https://github.com/piscongentine/station-announcement-maker) and Activity Studio, and keeps them up to date for you.

### Track Viewer
A fast **Track Viewer** (Tools menu) in a dark blueprint look: route opens in about a second, clear station and signal labels and direction arrows, **File &rarr; Save view as image**, and it no longer hangs when ReShade is installed.

---

## Updates

1. On start, the launcher checks this page and shows **what's new**: the notes of **every** version you missed.
2. **Update now** downloads one package with everything changed, so you can jump from any older version to the newest in one step.
3. Every file is checked before anything is replaced, old files are backed up, and if anything goes wrong ORTS INDIA is put back exactly as it was.

You can also check any time: **Tools &rarr; Check for ORTS INDIA updates**.

---

## Licence: GNU GPL 3.0

<p><a href="https://github.com/piscongentine/orts-india-source"><img src="https://img.shields.io/badge/View%20the%20source%20code-orts--india--source-19D39A?style=for-the-badge&logo=github&logoColor=white" alt="View the source code"></a></p>

ORTS INDIA is built on [Open Rails](https://www.openrails.org) and, like Open Rails, is free software under the **GNU General Public License, version 3 or later** (GPL-3.0); the full text is in [Copying.txt](Copying.txt).

**What the GPL means, in plain words:**
- **You may** use ORTS INDIA for anything, study how it works, share it, and change it.
- **Anyone who passes it on**, as it is or changed, **free or paid**, must pass on the **complete source code** with it (or a written offer of it), under the **same GPL-3.0 licence**, and keep the copyright and licence notices.
- **Selling it is allowed, hiding the source is not.** A paid copy must come with the same freedoms and the same source code as a free one; nobody may add restrictions the GPL doesn't allow.
- It comes **without any warranty**.

The complete source code of every release is in **[piscongentine/orts-india-source](https://github.com/piscongentine/orts-india-source)**. The startup intro film is ORTS INDIA's own artwork and is not part of the source code.

---

## Help, bugs and ideas

- **Found a bug?** [Open an issue](https://github.com/piscongentine/orts-india/issues). The launcher's **Report a bug** button fills in your version and the latest log for you.
- Your log is `ORTS INDIA Log.txt` on the desktop; saves and settings are in `%APPDATA%\ORTS INDIA`.

Thanks to the Open Rails team and to the Indian route and rolling-stock builders whose work brings Indian Railways to life.

<p align="center"><img src="docs/img/logo.png" width="48" alt=""><br><sub>Made in Bharat &middot; Piscongentine</sub></p>
