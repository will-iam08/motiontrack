<div align="center">

<img src="./docs/assets/icon.png" alt="MotionTrack architectural monogram logo" width="88" height="88" />

# MotionTrack

**A forearm wearable, iPhone companion app, and clinical dashboard that measure exercise reps, duration, and heart-rate check-ins in clinic and at home.**

<sub>University of Waterloo · ECE 198 · Group 65 · Built for the CCCARE exercise-tracking brief</sub>

<p>
  <img src="https://img.shields.io/badge/ECE_198-Group_65-0b6669?style=flat&labelColor=0f172a" alt="ECE 198 Group 65" />
  <img src="https://img.shields.io/badge/Hardware-ESP32_%C2%B7_MPU6050_%C2%B7_OLED-0369a1?style=flat&labelColor=0f172a" alt="ESP32 MPU6050 OLED" />
  <img src="https://img.shields.io/badge/Mobile-iOS_%C2%B7_SwiftUI_%C2%B7_BLE-0b6669?style=flat&labelColor=0f172a" alt="iOS SwiftUI BLE" />
  <img src="https://img.shields.io/badge/Web-React_19_%C2%B7_Express_5_%C2%B7_SQLite-0369a1?style=flat&labelColor=0f172a" alt="React 19 Express 5 SQLite" />
</p>

[Problem](#problem-we-are-solving) · [Demo](#web-demo) · [Curl test](#when-does-a-curl-count) · [Hardware](#hardware--rep-detection) · [Architecture](#system-architecture) · [Results](#wearable--software-test-results) · [Portals](#web-portals) · [Quick Start](#quick-start)

<p>
  <a href="./docs/assets/motion-track-demo.mp4?raw=true">
    <img src="./docs/assets/motion-track-demo-poster.png" alt="MotionTrack product film showing the 3D wearable teardown, rep simulator, live Patient HUD, and a Doctor care plan saved to SQLite" width="820" />
  </a>
</p>

<sup><em>Click the preview above to watch the 24-second product film (3D hardware teardown, live portals &amp; SQLite sync).</em></sup><br />
<sub><a href="./docs/assets/motion-track-demo.mp4?raw=true">Download film (MP4, 4.0 MB)</a> · <a href="./docs/assets/screenshots/interactive-showcase.png">Interactive simulator screenshot</a></sub>

</div>

---

## Problem we are solving

The University of Waterloo’s *F26 ECE 198 Project Overview* (pp. 1–3) asks teams to help CCCARE scale exercise care for older adults. **MotionTrack primarily addresses Sub Problem 2, Exercise Tracking and Measurement.** One instructor may supervise 10–12 participants in a session, or up to 30 program graduates, making it hard to see who completed their prescribed reps and who stopped early or over-exerted.

MotionTrack measures reps for biceps curls, shoulder presses, and back rows. The wearable counts a rep only when the movement satisfies that exercise’s lift, timing, and return rules, then shows progress directly on its OLED display. The dashboard gives clinicians a verified record of reps, duration, and before-and-after heart-rate check-ins.

- **Sub Problem 1 — Scale Personalized Care:** Clinicians configure per-exercise rep targets and a post-workout heart-rate range in a shared care plan; the dashboard flags completed sets against those targets automatically.
- **Sub Problem 3 — Remote (At-Home) Care:** Participants view their prescribed targets and record sets at home. The iPhone app queues workouts offline and retries idempotently once reconnected so their assigned clinician can review sessions remotely.

---

## Web Demo

The [24-second product film](./docs/assets/motion-track-demo.mp4?raw=true) shows the 3D wearable teardown, the wrist-sensor rep simulator, a live Patient workout (`PUT /api/app/live`), and a Doctor care-plan save (`PUT /api/participants/:id/plan`) verified in SQLite. It uses simulated sessions and sample accounts.

<div align="center">
  <img src="./docs/assets/screenshots/interactive-showcase.png" alt="MotionTrack interactive wrist-sensor rep simulator showing Bicep curl threshold detection and live OLED readout" width="820" />
</div>

To try it locally, open [`/#interactive-demo`](http://localhost:5173/#interactive-demo) after [starting the web app](#quick-start). Pick **Bicep curl**, **Shoulder press**, or **Back row**, then drag the slider or select **Simulate 1 rep**. The OLED increments only after a valid return, while **Try shallow lift** demonstrates partial-rep rejection. No account or hardware is required.

### When does a curl count?

Both simulated curls take 2.6 seconds. The counter doesn’t change at the top of either lift. Only one return adds a rep.

<div align="center">
  <img src="./docs/assets/curl-trace.svg" alt="Simulated curl inputs: a 40° lift falls short of 45°. A 55° lift counts only when the arm returns to 20°." width="820" />
</div>

The [ESP32 counter](mobile/Firmware/MotionTrack/TiltRepCounter.h) waits for a lift of at least **45°** from the bottom, then a return to within **20°** of rest. The gap between the [two thresholds](mobile/Firmware/MotionTrack/ArmCurlCounter.h) keeps small movements near the top from adding extra reps.

[Compare the two test inputs](mobile/tests/motion.cpp) · [Try the simulator locally](#web-demo) · [See physical trials](#physical-prototype-trials)

---

## Overview

**MotionTrack** syncs three core measurements for every recorded set:

1. **Exercise & target** — Biceps curl (`Arm Curl`), Shoulder press, or Back row (1–50 target reps).
2. **Verified repetitions** — Counted locally on the ESP32 and displayed live on the SSD1306 OLED.
3. **Elapsed time & heart rate (BPM)** — Before-and-after pulse readings via the iOS camera PPG estimator or pulse sensor.

A set is marked **Complete** only when all target reps finish and both heart-rate check-ins are recorded (otherwise **Incomplete**). Retried HTTPS uploads from the phone are idempotent (`client_id`) and never double-count. The web platform exposes **Patient** (`/`), **Doctor** (`/doctor`), and **Admin** (`/admin`) portals backed by `participant`, `staff`, and `admin` roles in the API and database.

---

## Hardware & Rep Detection

<div align="center">
  <img src="./docs/assets/hardware-architecture.png" alt="MotionTrack hardware wiring and power topology connecting MPU6050, ESP32 DOIT DevKit V1, SSD1306 OLED, 9V power regulator, and iPhone BLE" width="820" />
</div>

### Wearable Hardware Architecture

| Subsystem | Part / Interface | Connection & Responsibility |
| :--- | :--- | :--- |
| **Microcontroller** | `ESP32 DOIT DevKit V1` | Runs IMU calibration, local rep-counting state machine, workout timer, and BLE GATT service |
| **Motion Sensor** | `MPU6050` (3-axis accel + gyro) | I²C (`GPIO 32 SDA`, `GPIO 33 SCL`); measures forearm tilt & vertical displacement |
| **Wearable Display** | `SSD1306 OLED` (128×64) | I²C (`GPIO 21 SDA`, `GPIO 22 SCL`); renders calibration prompts, live count, and set summary |
| **Power Rail** | `9 V` battery → Breadboard regulator | Regulated `+3.3 V` and common `GND` feeding ESP32, MPU6050, and SSD1306 OLED |
| **Enclosure** | 3D-printed *Diamond Ends* PLA case | Single-strap forearm mount aligning the IMU axis cleanly while keeping the OLED glanceable |
| **Wireless Link** | Bluetooth Low Energy (BLE) | Exchanges workout config and live counts with iOS; ESP32 continues counting if BLE drops |

### Wrist-Strapped Rep Detection & Firmware Checks

For all three exercises, strap the `MPU6050` snugly **just above the wrist** of the working arm (holding still until **`Hold wrist still`** clears on the OLED for Shoulder press and Back row). Rep counting runs on-device (`TiltRepCounter.h` / `WristRepCounter.h`) and increments **only on the return**:

1. **Bicep curl (arm lowered, elbow by side):** Lift at least **45°** from the bottom, then lower to within **20°** of rest. The attempt must last at least **0.5 s**, with at least **0.1 s** between crossing **45°** and returning. The first completed rep sets the lift direction.
2. **Shoulder press (hand at shoulder height):** Press overhead (**≥ 12 cm** lift) and lower back to shoulder height (**≥ 10.2 cm** return, **≥ 30 cm** combined).
3. **Back row (lean forward, arm hanging):** Pull hand toward the hip (**≥ 10 cm** lift) and lower until hanging again (**≥ 8.5 cm** return, **≥ 25 cm** combined).
- **Press & row timing/symmetry guard:** Each direction must last **≥ 0.22 s**, with estimated return within **42%–380%** of lift distance.

---

## System Architecture

<div align="center">
  <img src="./docs/assets/software-architecture.png" alt="MotionTrack system dataflow from ESP32 BLE calibration and rep counting to iPhone offline HTTPS sync, Express 5 API, SQLite/Turso, and React 19 portals" width="820" />
</div>

### iPhone Companion & Camera PPG Pulse Check

<div align="center">
  <img src="./docs/assets/mobile-pulse.png" alt="MotionTrack SwiftUI iPhone companion app measuring fingertip optical camera PPG heart rate before a workout" width="820" />
</div>

- **Bluetooth Workout Session (`mobile/MotionTrack/`):** Calibrates the forearm sensor while resting, configures exercise type & rep target, mirrors live counts over BLE, and lets participants stop early without losing completed reps.
- **Camera PPG Pulse Estimation:** Measures fingertip pulse waveform before and after sets via rear lens or front screen-light on iPhone 17 Pro / Pro Max (see [mobile/README.md](mobile/README.md#iphone-camera-pulse)).
- **Offline Sync Queue + Dual Storage Backend:** Queues completed sets offline and retries idempotently over HTTPS to the Node + Express 5 backend, storing records in local SQLite (`backend/data/ece198.sqlite`) or hosted Turso libSQL (`TURSO_DATABASE_URL`, `TURSO_AUTH_TOKEN`).
- **Legacy Wi-Fi Compatibility:** Direct ESP32-to-server Wi-Fi sketches under [firmware/](firmware/README.md) remain intact alongside the unified BLE + iPhone architecture in [mobile/Firmware/](mobile/setup-guide.md).

### Repository Layout

```text
motiontrack/
├── mobile/          # SwiftUI iOS app, BLE firmware & host tests
│   ├── MotionTrack/ # BLE tracker, camera PPG & offline SyncCore
│   ├── Firmware/    # PlatformIO BLE firmware & wrist rep counters
│   └── tests/       # C++ rep simulations & Swift checks (run.sh)
├── firmware/        # Legacy Wi-Fi & single-file BLE sketch + tests
├── backend/         # Node 24 + Express 5 + SQLite/Turso API & CLI
├── frontend/        # React 19 + Vite dashboard (Patient/Doctor/Admin)
├── docs/
│   ├── assets/      # Icon, film, schematics & portal screenshots
│   ├── guides/      # User portal guide & course demo script
│   └── design/      # Approved system design specification
└── render.yaml      # Render deployment blueprint (Node 24 + Turso)
```

---

## Wearable & Software Test Results

### Physical Prototype Trials

Group 65 tested the assembled wearable; results are normalized to a 50-rep scale.

| Exercise | Equivalent reps detected / 50 | Detection rate |
| :--- | ---: | ---: |
| Biceps curls | Nearly 50 / 50 | Nearly 100% |
| Shoulder presses | 45–47.5 / 50 | 90–95% |
| Back rows | About 45–47.5 / 50 | About 90–95% |

Shoulder presses missed ~1–2 reps per 20 (45–47.5 / 50), and back rows tracked similarly in testing. See [on-device verification steps](mobile/setup-guide.md#verify-the-setup) for manual-count validation.

### Simulated Rep Counts

The [curl benchmark](mobile/tests/accuracy.cpp) and [wrist counter checks](mobile/tests/wrist.cpp) run synthetic motion traces through the firmware counters.

| Exercise & test input | Expected | Counted | Shortfall | Overcount |
| :--- | ---: | ---: | ---: | ---: |
| Biceps curls, standard simulation | 10,000 | 10,000 | 0 | 0 |
| Biceps curls, higher-noise stress test | 4,000 | 3,998 | 2 | 0 |
| Shoulder presses & back rows, wrist sim | 224 | 224 | 0 | 0 |

Each curl benchmark also ran 1,400 rejection trials (partial lifts, tremor, strap adjustments), with zero false-positive overcounts.

### Automated Software Checks

- **Web platform:** **68 backend API/database tests** (`node --test`) and **84 frontend Vitest tests + Vite production build** pass cleanly.
- **Firmware & mobile:** Legacy firmware passed 27 C++ host checks, and the mobile suite passed motion/workout simulations, Swift BLE packet decoding, offline sync, and synthetic camera PPG checks (verified at `fbe3ead`).

---

## Web Portals

Every portal pairs high-contrast `18px` clinical legibility (`>= 48px` hit targets, WCAG AA+ contrast, full keyboard navigation, and `prefers-reduced-motion` support) with a clean ceramic-white clinical interface and an anodized titanium hardware simulator.

| Patient — Live Workout (`/`) | Patient — Progress (`/`) |
| :---: | :---: |
| <img src="./docs/assets/screenshots/patient-live.png" alt="Patient Overview showing the live Arm Curl rep counter HUD and heart-rate checkpoints" width="400" /> | <img src="./docs/assets/screenshots/patient-progress.png" alt="Patient Progress showing multi-day completed exercise bars and summary totals" width="400" /> |
| **Doctor — Triage Console (`/doctor`)** | **Admin — Clinic Overview (`/admin`)** |
| <img src="./docs/assets/screenshots/doctor-console.png" alt="Doctor console showing patient cohort metrics, filters, and live activity status" width="400" /> | <img src="./docs/assets/screenshots/admin-overview.png" alt="Admin overview showing clinic-wide patients, doctors, sessions, devices, and active workouts" width="400" /> |

- **Patient (`/`):** Follows live workouts in **Overview**, inspects synced sets in **History**, reviews multi-day totals & heart-rate zones in **Progress**, and messages their clinician in **Messages**.
- **Doctor (`/doctor`):** Triages assigned cohorts by live activity and follow-up flags, replies to patient messages, edits care-plan rep & BPM targets, and prints clinical reports.
- **Admin (`/admin`):** Monitors clinic-wide activity, assigns patients to doctors, and manages clinician accounts.

---

## Quick Start

Run the full web platform locally **without hardware** (requires **Node.js 24+**):

```bash
# Terminal 1 — Express 5 + SQLite API (:3000)
cd backend && npm ci
test -f .env || cp .env.example .env
npm start
```

```bash
# Terminal 2 — React 19 + Vite Dashboard (:5173)
cd frontend && npm ci
test -f .env.local || cp .env.example .env.local
npm run dev
```

Visit **http://localhost:5173/** (Patient), **/doctor**, or **/admin**, or open [/#interactive-demo](http://localhost:5173/#interactive-demo) directly without signing in. See the [course demo guide](docs/guides/demo.md) for the full walkthrough.

### Test Suites

| Component | Command | Covers |
| :--- | :--- | :--- |
| **Backend API & DB** | `cd backend && npm test` | Auth/roles, sessions, triage counts, BPM aggregates, care plans, messages, migrations, SQLite/Turso & CLI |
| **Frontend UI** | `cd frontend && npm test && npm run build` | Care-plan validation, CSV export, exercise/BPM helpers, cohort filters, onboarding & Vite build |
| **Legacy Firmware** | `bash firmware/tests/run.sh` | C++17 host tests for motion thresholds & sensor logic |
| **Mobile & BLE** | `bash mobile/tests/run.sh` | Rep simulations, BLE packet decoding, offline sync & camera PPG |

### Documentation Index

- [docs/guides/user-guide.md](docs/guides/user-guide.md) — Patient, doctor, and admin portal walkthrough
- [docs/guides/demo.md](docs/guides/demo.md) — Complete demo setup (synthetic device, ESP32, Cloudflare Tunnel, email bot)
- [backend/README.md](backend/README.md) — REST API, device protocol, SQLite/Turso schema & demo seeding (`DEMO_*_PASSWORD`)
- [frontend/README.md](frontend/README.md) — Vite environment setup, proxy configuration & synthetic device flags
- [firmware/README.md](firmware/README.md) · [mobile/README.md](mobile/README.md) · [mobile/setup-guide.md](mobile/setup-guide.md) — Wiring, flashing, BLE setup & iPhone camera PPG
- [docs/design/2026-11-18-motiontrack-design.md](docs/design/2026-11-18-motiontrack-design.md) — Approved engineering design record

---

## Team & Credits

**University of Waterloo · ECE 198 · Group 65**  
Jimmy Luo · Leo Xu · William Li · Zhexuan Li

**References:** University of Waterloo ECE 198 CCCARE project brief · Espressif ESP32 · TDK InvenSense MPU-6050 · Solomon Systech SSD1306 documentation.

<details>
<summary><strong>AI Disclosure &amp; Integrity Note</strong></summary>

Artificial intelligence tools (Claude / Anthropic and ChatGPT / OpenAI, Fall 2026) assisted with code implementation across firmware, mobile, and web software as well as CAD rendering and diagram illustration. System design, software architecture, sensing logic, hardware circuitry, physical prototyping, testing, and verification were completed and reviewed by **Group 65**. No real patient or identifiable clinical data was used.

</details>
