# LAST 100 LITRES

2042. A city's water supply has collapsed, and you have 100 litres, 72 hours, and four districts that all need more. You are the Emergency City Water Commander

**Developers:** Satvik P, Sanjay S, Rajath Kiran Gowda S, Nandu Krishna KS

## Play online (hosted, no Intel AI)
- **Live Game:** [Play Last 100 Litres on Render](https://last-100-litres.onrender.com/) (AQUA uses rule-based analysis in this version.)

## Demo gameplay
- [Watch Demo Gameplay (Google Drive)](https://drive.google.com/file/d/1F0pbYcP7cpPqMSU-WgRtuM-R746vVhx8/view?usp=sharing)

## How to run (Intel AI edition — use this for judging)
1. Clone this repository (or download the ZIP) and open the `intel/` folder.
2. Double-click `START_LAST100.bat`. The console window runs the Intel OpenVINO AI server, so keep it open.
   - The first run creates a Python environment, installs OpenVINO, and downloads the AQUA language model (~1 GB). This takes 10–15 minutes and requires internet; subsequent runs start in seconds.
   - Python 3.10–3.13 is required (tested with 3.11) from python.org (check **"Add Python to PATH"** during installation).
3. The game opens in your browser at `http://127.0.0.1:8765`. Click **New game**.
4. Press `I` in-game to open the Intel OpenVINO telemetry panel.

> **Quick-start alternatives:**
> - Run `START_FAST_NO_LLM.bat` to start Intel AI without the language model.
> - Open `last-100-litres.html` directly in a browser to play without Intel AI (AQUA falls back to rule-based analysis).

## Controls

| Key | Action |
| --- | --- |
| `W` `A` `S` `D` | Move |
| `Shift` | Run |
| `Space` | Jump |
| Mouse | Look (click the view first) |
| `E` | Interact |
| `M` | City map |
| `1`–`5` | Simulation speed (`1x`, `2x`, `4x`, `8x`, `16x`) |
| `P` | Pause |
| `I` | Intel telemetry panel |
| `Esc` | Menu |
| `Enter` | Skip cinematic |

## Intel technology
- **Forecasting:** An OpenVINO neural network forecaster predicts each district's stability 6 and 12 hours ahead (error: **7.8** points vs. **11.0** for a naive baseline).
- **Intel AI Optimise:** A button in the city control panel that scores 4,096 water allocation plans in a single batched OpenVINO call across **every Intel device** (CPU, GPU, NPU) and displays per-device timing. Measured on an Intel Core i7-13700H laptop: **Iris Xe GPU 0.97 ms** vs. **CPU 1.97 ms**.
- **AQUA Advisor:** A `Qwen2.5-1.5B` INT4 language model running fully offline via OpenVINO GenAI on the **Intel Iris Xe GPU** at ~16 tokens/s.
- **Live telemetry:** Real-time latency, tokens/s, active devices, and FPS are shown in-game.

## Gameplay
- Allocate 95 L (5 L is sealed for the finale) across Hospital, Residential, Industrial, and Public districts via a clickable isometric city panel.
- 72-hour simulation tracking stability, infrastructure, and trust, featuring 11 named NPCs, random and conditional events, 5 moral dilemmas, and the **Final 5 Litres** cinematic.
- Command centre equipped with a wall-mounted city map, allocation console, and working stations: AQUA, Classified Investigation, Communications, Time Control, and Emergency Operations.
- **The Hidden Water Conspiracy** (optional investigation):
  - 16 pieces of evidence across 6 categories, an evidence journal, classified documents, and a connection board.
  - 6 conspiracy NPCs with individual trust and memory.
  - A secret pipeline, a factory decision, and a hidden 30 L contaminated reservoir requiring purification and pump repair.
  - Three paths: **expose**, **exploit**, or **hide**.
- **The First Rain finale (Hour 72):** When the storm breaks, you have one playable minute to catch it—open district valves (`1`–`4`, max 2 at once) where AQUA reports the heaviest rain to refill empty reservoirs. Ten years later in **2052**, the city recovers with rainwater harvesting, recharge pits, storage tanks, and repaired leaks. Closes with: *"The last 100 litres must never come. Save water today."*
- **9 endings:** A–F, plus G (*The Price of Power*), H (*The Silent Commander*), and I (*The Truth Will Prevail*), with ending cards showing the litres of rain caught.
- Includes save/continue, settings, an in-game guide, and a Developers screen.

## Built and tested on Intel Windows
See [WINDOWS_BUILD_AND_TEST_REPORT.txt](WINDOWS_BUILD_AND_TEST_REPORT.txt). The game was built from source and tested on an Intel Core i7-13700H laptop running Windows 11, covering a full 72-hour playthrough, a conspiracy path, and endings G/H/I. A First Rain finale test (`tests/first-rain.mjs`) was added afterwards and is included in `run-tests-windows.bat`.

To rebuild and re-test locally, run `run-tests-windows.bat` from the repository root (requires Node.js 18+ and Microsoft Edge).

## Repository contents
- `intel/` — Intel AI edition (`START_LAST100.bat`, `aqua_server.py`, `forecast_weights.json`, `last-100-litres.html`, `train.py`, `gen.js`).
- `docs/index.html` — Prebuilt static bundle.
- `src/`, `build.mjs`, `package.json` — Source code (Three.js 0.170, bundled with esbuild). Run `npm install && node build.mjs` to output `dist/index.html`.
- `tests/`, `run-tests-windows.bat` — Automated headless Microsoft Edge tests for Windows.
- `DEMO_SCRIPT.md` — 3-minute judging demo script.
- `screenshots/` — Game screenshots.


Co-authored-by: Satvik P <satvik@example.com>
Co-authored-by: Rajath Kiran Gowda <rajath@example.com>
Co-authored-by: Nandu Krishna KS <nandu@example.com>
