# Adaptive-Visualization-of-Urban-Flood-Simulations
Browser and VR prototype of HALO (Hazard-Aware Level Of detail), an error-bounded adaptive visualization of urban flood simulations. Synthetic Bengaluru catchment demonstration.'

It simulates a lake-overflow and drain-blockage flood on a **synthetic** catchment inspired by Bellandur lake and the Outer Ring Road (September 2022), and demonstrates the HALO adaptive-visualization method on the live flood. It is a demonstration only: the terrain is invented, the model is simplified and uncalibrated, and the results must not be used for decisions.

---

> **Single-file version.** `index.html` contains the whole prototype (page, styles, three.js and all code), so it runs on its own: double-click it, or upload it to GitHub and enable Pages. The folder layout below describes the multi-file version (`FloodPrototype.zip`), which is easier to edit.

## Author

**Dr Shreenidhi H. Bhat**, Assistant Professor, School of Computer Engineering, Manipal Institute of Technology, MAHE, Manipal.
Version 1.0, November 2026. Released under the MIT licence (see `LICENSE`).

## 1. What is in the folder

```
FloodPrototype/
├── index.html            the page (open this)
├── css/style.css         layout and colours
├── js/simcore.js         flood model: 96 × 96 grid, 5 m cells, shallow-water "virtual pipes" method
├── js/halo.js            HALO: adaptive quadtree, error metrics, 2-D quadtree view
├── js/app.js             3-D scene (three.js), controls, street view, VR, charts
├── lib/three.min.js      three.js r128 (included, so no internet is needed)
├── lib/OrbitControls.js  camera controls for the aerial view
├── start_server_windows.bat   starts a local web server on Windows
├── start_server_mac_linux.sh  starts a local web server on macOS / Linux
├── LICENSE               MIT licence
└── README.md             this file
```

## 2. Requirements

* A computer with **Google Chrome** or **Microsoft Edge** (recent version).
* Graphics that support WebGL (any laptop or desktop from the last ten years).
* Optional, for the local server: **Python 3** (free, from python.org) or **VS Code** with the *Live Server* extension.
* Optional, for VR: a **Meta Quest 2, 3 or 3S** headset.

No installation of Node.js, Unity or any other software is required.

## 3. Step-by-step setup on Windows

### Option A – quickest (no installation)

1. Download `FloodPrototype.zip`.
2. Right-click it → **Extract All…** → choose a folder, e.g. `D:\Projects\FloodPrototype`.
3. Open the extracted folder and double-click **`index.html`**.
   If it opens in another program, right-click → **Open with** → **Google Chrome** (or Edge).
4. The 3-D city appears. Press **Play**.

Everything works this way except **Enter VR**, which browsers allow only from a web server (Option B or C).

### Option B – local web server (needed for VR testing and recommended for development)

**B1. With Python**

1. Install Python 3 from https://www.python.org/downloads/ . During installation tick **“Add python.exe to PATH”**.
2. Open the `FloodPrototype` folder and double-click **`start_server_windows.bat`**.
   A black window opens and says `Serving HTTP on … port 8000`. Keep it open.
3. In Chrome, go to **http://localhost:8000**.
4. To stop the server, close the black window.

(Manual alternative: open *Command Prompt*, type `cd /d D:\Projects\FloodPrototype` then `python -m http.server 8000`.)

**B2. With VS Code (if you prefer an editor)**

1. Install VS Code from https://code.visualstudio.com/ .
2. Open VS Code → **File → Open Folder…** → select `FloodPrototype`.
3. Click the **Extensions** icon on the left, search **Live Server** (by Ritwick Dey) and click **Install**.
4. Right-click `index.html` in the file list → **Open with Live Server**. The page opens at `http://127.0.0.1:5500`.
   Any change you save in a `.js` or `.css` file reloads the page automatically.

## 4. Setup on macOS or Linux

1. Unzip the folder.
2. Option A: double-click `index.html`.
3. Option B: open Terminal in the folder and run `sh start_server_mac_linux.sh` (or `python3 -m http.server 8000`), then open **http://localhost:8000**.

## 5. Running it in VR on a Meta Quest

VR in the browser (WebXR) needs a secure address: **https://…** or **localhost**.

### Option C1 – USB cable (works offline)

1. On the Quest, enable **Developer Mode** (Meta Horizon phone app → Devices → Headset settings → Developer Mode).
2. On the PC, install **Android Platform Tools** (adb): https://developer.android.com/tools/releases/platform-tools . Unzip it, e.g. to `C:\platform-tools`.
3. Start the local server (Option B1) so the page is at `http://localhost:8000`.
4. Connect the Quest by USB-C, put on the headset and accept **Allow USB debugging**.
5. In Command Prompt run:
   ```
   cd C:\platform-tools
   adb devices
   adb reverse tcp:8000 tcp:8000
   ```
   `adb devices` should list the headset.
6. In the headset, open **Meta Quest Browser** and go to **http://localhost:8000**.
7. Choose **Street level**, then **Enter VR**. Use the thumbstick to move and the trigger to pause or play.

### Option C2 – free web hosting (no cable; shareable link)

1. Create a free account at https://github.com and a new public repository, e.g. `flood-prototype`.
2. Click **Add file → Upload files**, drag in **the contents** of `FloodPrototype` (index.html, css, js, lib), and commit.
3. Go to **Settings → Pages** → Source: **Deploy from a branch** → Branch **main**, folder **/ (root)** → **Save**.
4. After a minute the site is at `https://<your-username>.github.io/flood-prototype/`. Open that address in Meta Quest Browser and press **Enter VR**.

## 6. How to use the prototype

| Control | What it does |
|---|---|
| Scenario presets, rainfall, blockage | Change the storm (30–220 mm) and how blocked the drains are |
| Lake bund breach / Mitigation | Test a bund failure, or desilted drains and a wider ORR culvert |
| Play / Reset / Speed | Run the 8-hour storm at up to 20 simulated minutes per second |
| Aerial / Street level | Orbit the city, or walk at eye height (W A S D or arrow keys, drag to look) |
| Click the water | Shows depth, velocity, hazard class and what it means for people and vehicles |
| Colour water by hazard class | H1–H6 classes (simplified from Australian Rainfall and Runoff) |
| **Show HALO method panel** | Opens the HALO panel (below) |
| **Draw the 3D water from the selected method** | The 3-D (and VR) water is drawn from the chosen method’s blocks, so you can see what each method loses |

### The HALO panel

* **Method**: Full resolution, Uniform 4 × 4 blocks, View-dependent LOD (depth error only), or HALO.
* **τη**: how much depth error is allowed in a block (grows with distance from the viewer).
* **τ∂**: how far the wet/dry edge may move (in 5 m cells).
* The square map shows the quadtree. White line: true wet/dry edge. Red line: true 0.3 m hazard line.
* The table compares all four methods every 0.35 s: number of blocks, % of full resolution, maximum depth error, largest wet/dry edge shift, and how many hazard zones (> 0.3 m) disappear.

What to look for: once the ORR floods, view-dependent LOD often uses fewer blocks but shifts the edge by tens of metres and can lose a hazard zone; HALO keeps the edge within τ∂ and loses no hazard zone, while still using only a small fraction of the cells. Move the camera and watch blocks near you become finer.

## 7. How the prototype relates to the full research plan

| Research component | Prototype | Planned full system |
|---|---|---|
| Data | Synthetic terrain in `simcore.js` | CartoDEM / drone DEM, INSAT-3DR/3DS rainfall, OSM, drains |
| Flood solver | Virtual-pipes shallow-water model in `simcore.js` | LISFLOOD-FP 8.0 on GPU, plus a U-Net/ConvLSTM surrogate |
| HALO | CPU quadtree in `halo.js` (depth error, wet/dry edge, hazard line, distance-based tolerance) | GPU implementation with screen-space error and error-driven temporal keyframes |
| VR | three.js + WebXR in `app.js` | Unity + OpenXR on Quest 3/3S and PC VR |
| Evaluation | Live comparison table | Benchmarks against four baselines and a user study (N = 36) |

## 8. Changing things

* Grid, terrain, lake, roads, buildings: `createSim()` in `js/simcore.js`.
* Storm shape and drain capacity: `rainRate()` and `roadInlet` in `js/simcore.js`.
* HALO rules: `compute()` in `js/halo.js` (the three `split = true` lines are the three HALO conditions).
* Hazard threshold (0.3 m) and wet threshold (2 cm): `HAZ` and `WET` at the top of `js/halo.js`.

## 9. Troubleshooting

| Problem | Fix |
|---|---|
| Blank grey page | Use Chrome or Edge; check that `lib/three.min.js` is in the `lib` folder |
| “Enter VR” is greyed out | Open the page through `http://localhost:8000` (Option B) or https (Option C2), in a WebXR browser such as Meta Quest Browser |
| `python` is not recognised | Reinstall Python and tick “Add python.exe to PATH”, or use VS Code Live Server |
| `adb devices` shows nothing | Enable Developer Mode, use a data-capable USB-C cable, accept the prompt inside the headset |
| Slow on an old laptop | Lower the speed slider, untick *Show rain*, close the HALO panel |
| Fonts look different offline | Normal: the page falls back to system fonts without internet |

