# Kaeris — Playtest & Releases

Welcome to the **Kaeris** playtest repository!

**Kaeris** is a 2D action-platformer / metroidvania featuring momentum-driven scythe combat, parrying and ripostes, directional slashes and pogoing, wall-climbing, Shadow Dash, Kinetic Wave / Overdrive, and multi-phase boss fights.

> This repository distributes **playable test builds** and collects **bug reports & playtest feedback** (no source code is hosted here).

---

## Download Latest Build

Grab the latest archive from [**Releases**](https://github.com/ralphy127/Kaeris-Playtest/releases/latest):

| Platform | File | Notes |
|---|---|---|
| **macOS (Apple Silicon — M1 / M2 / M3 / M4)** | `Kaeris-macos-arm64.zip` | macOS 12+ |
| **macOS (Intel)** | `Kaeris-macos-x86_64.zip` | macOS 12+ |
| **Windows (x86_64)** | `Kaeris-windows-x86_64.zip` | Windows 10 / 11 (64-bit) |
| **Linux (x86_64)** | `Kaeris-linux-x86_64.tar.gz` | Ubuntu 22.04+ / modern distros |
| **Linux (ARM64 / aarch64)** | `Kaeris-linux-arm64.tar.gz` | Ubuntu 22.04+ / ARM64 VMs & SBCs |

All required libraries (`SDL2`, `SDL2_image`) are bundled inside each package — no extra installations needed.

---

## How to Run

### macOS
1. Unzip the downloaded archive and move `Kaeris.app` anywhere (e.g., `Desktop` or `Applications`).
2. Because test builds are ad-hoc signed (not notarized by Apple), macOS Gatekeeper may block the first launch. Bypass it with either method:
   - **Finder:** Right-click `Kaeris.app` → **Open** → **Open**
   - **Terminal:**
     ```bash
     xattr -dr com.apple.quarantine Kaeris.app
     open Kaeris.app
     ```

### Windows (x86_64)
1. Unzip `Kaeris-windows-x86_64.zip` anywhere.
2. Open the `Kaeris` folder and double-click `Kaeris.exe`.
3. If Windows SmartScreen warns about an unrecognized app on first launch, click **More info** → **Run anyway**.

### Linux (x86_64 / ARM64)
```bash
tar -xzf Kaeris-linux-<arch>.tar.gz
cd Kaeris
./run.sh
```

---

## Controls

| Key | Action |
|---|---|
| `Left` / `Right` | Move |
| `Up` / `Down` | Aim (Up-Slash / Down-Slash / Pogo) |
| `Z` | Jump / Wall Jump |
| `X` | Attack / Riposte |
| `C` | Shadow Dash *(once unlocked)* |
| `S` | Parry |
| `A` (hold) | Heal |
| `E` | Kinetic Wave / Overdrive *(once unlocked)* |
| `Q` | Interact (NPCs, chests, levers, checkpoints) |
| `H` | Toggle controls overlay |
| `F11` | Toggle fullscreen / windowed |
| `R` | Reset current run |
| `ESC` | Close dialogue / Quit |

---

## What to Test

Feedback on any of the following is especially helpful:
- **Movement & game feel:** jumping, wall-climb, Shadow Dash, pogoing off spikes/enemies.
- **Combat & difficulty:** slash responsiveness, parry timing, ripostes, enemy readability, boss fight pacing.
- **Clarity & onboarding:** whether mechanics and progression goals are clear without external hints.
- **Audio & visuals:** volume balance, hitstop/camera shake, lighting readability, frame pacing.
- **Stability:** crashes, softlocks, stuck hitboxes, or broken room transitions.

---

## Reporting Bugs & Sending Feedback

Please open an issue using one of the templates in [**Issues**](https://github.com/ralphy127/Kaeris-Playtest/issues/new/choose):
- **Bug Report** — crashes, glitches, softlocks, visual/audio bugs.
- **Playtest Feedback** — impressions on controls, combat, difficulty, and pacing.

### Attaching `kaeris.log`
The game automatically writes a log file on every run. Please attach it to bug reports whenever possible:
- **macOS:** `~/Library/Application Support/Kaeris/Kaeris/kaeris.log`
- **Linux:** `~/.local/share/Kaeris/Kaeris/kaeris.log`
- **Windows:** `%APPDATA%\Kaeris\Kaeris\kaeris.log`
