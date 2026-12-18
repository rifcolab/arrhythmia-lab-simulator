# Arrhythmia Lab — ECG & Intervention Simulator

An interactive, single-file web-based **ECG & ACLS Intervention Simulator** designed for medical education. It renders a real-time Lead II sweeping electrocardiogram calibrated to `25 mm/s`, tracks patient hemodynamics minute-by-minute, and simulates clinical and pharmacological responses across **12 cardiac rhythm scenarios** (from Sinus Rhythm to Cardiac Arrest).

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-2ea44f?logo=github)](https://ricozumab.github.io/arrhythmia-lab-simulator/)
![Zero Dependencies](https://img.shields.io/badge/Dependencies-None%20(Vanilla%20HTML%2FCSS%2FJS)-3b82f6)

## Live Demo

Try it directly in your browser: **[ricozumab.github.io/arrhythmia-lab-simulator](https://rifcolab.github.io/arrhythmia-lab-simulator/)**

## Key Features

- **Real-Time Calibrated ECG Monitor (Lead II):** HTML5 Canvas sweeping monitor at `25 mm/s` (`125 px/s`, `4×` oversampling per pixel) with a minor/major ECG grid (`1 mm` / `5 mm`), erase-bar cursor, phosphor sweep tip, and visual transient effects (shock flash, AV block pauses, CPR compression artifacts, and transcutaneous pacing spikes).
- **Optional Audio Monitor:** Built-in Web Audio API QRS beep tone and shock audio cues (toggleable on/off in the header).
- **12 Rhythm Scenarios with Stability Toggle:** Configure scenarios as **Stable** or **Unstable**, including a structural heart disease comorbidity edge-case toggle for SVT.
- **Hemodynamic & Vital Sign Tracking:** Live display of Heart Rate (`bpm`), Blood Pressure (`mmHg`), `SpO2` (`%`), Pulse status (`TERABA` / `TIDAK ADA`), untreated duration, arrest window counter, and intervention attempts.
- **Minute-by-Minute Clinical Progression:** Use **Observasi (+1m)** to inspect clinical findings or **Majukan +1m** to simulate untreated deterioration (e.g., VT/Torsades degenerating to VF, severe bradycardia progressing to asystole, or arrest windows leading to simulated mortality).
- **Clinical & Educational Log:** Real-time, color-coded event log explaining the physiological rationale behind each action, warning against contraindications (such as AV nodal blockers in WPW or R-on-T unsynchronized shocks on a pulsing patient), and highlighting ACLS cues like `5H/5T` in PEA.
- **Indonesian Language Interface:** UI labels, clinical status descriptions, and educational feedback are written in Bahasa Indonesia.

## Simulated Rhythms (12 Scenarios)

| Rhythm | Category | Shockable Status |
| :--- | :--- | :--- |
| **Sinus Rhythm** | Normal Baseline | Non-Shockable |
| **Atrial Fibrillation (AF)** | Supraventricular | Non-Shockable |
| **Atrial Flutter** | Supraventricular | Non-Shockable |
| **Supraventricular Tachycardia (SVT)** | Supraventricular | Non-Shockable *(includes structural heart edge-case)* |
| **WPW Syndrome (Pre-eksitasi / Bundle of Kent)** | Pre-excitation | Non-Shockable *(AV blockers contraindicated)* |
| **Ventricular Tachycardia (VT with Pulse)** | Ventricular | Sync Cardioversion Only |
| **Pulseless VT (pVT)** | Cardiac Arrest | **Shockable** |
| **Torsades de Pointes (TdP)** | Polymorphic VT | **Defib / MgSO4** |
| **Bradikardia Berat** | Bradyarrhythmia | Non-Shockable |
| **Ventricular Fibrillation (VF)** | Cardiac Arrest | **Shockable** |
| **Pulseless Electrical Activity (PEA)** | Cardiac Arrest | Non-Shockable |
| **Asistol (Flatline)** | Cardiac Arrest | Non-Shockable |

## Available Interventions

- **Obat Kontrol Laju (BB / CCB)** — Rate control for stable AF/Flutter (warns/deteriorates if used in unstable states, WPW, or VT).
- **Manuver Vagal** — Physical maneuver for SVT; transiently reveals sawtooth/fibrillatory waves in Flutter/AF.
- **Adenosin IV Cepat (6–12 mg)** — First-line pharmacologic conversion for SVT; induces transient AV block diagnostic pause.
- **Kardioversi Tersinkron (Sync)** — Synchronized shock for unstable or refractory tachyarrhythmias with a pulse.
- **Antiaritmia IV (Amiodaron / Prokainamid)** — Class III/IA support for stable VT, WPW (Procainamide), or refractory shockable arrest adjunct.
- **Defibrilasi (Unsynchronized 200J)** — Primary electrical therapy for VF, pVT, and Torsades de Pointes (simulates **R-on-T** risk if used on a pulsing patient).
- **CPR + Epinefrin 1 mg IV** — ACLS resuscitation cycles that maintain perfusion, extend the resuscitation window, and drive ROSC probability in PEA/Asystole.
- **Magnesium Sulfat (MgSO4 2g IV)** — Primary stabilizer for Torsades de Pointes.
- **Atropin IV / Transcutaneous Pacing (TCP)** — Escalating management for severe bradycardia (second activation engages TCP capture at `72 bpm`).

## How to Use

1. Open the [live demo](https://ricozumab.github.io/arrhythmia-lab-simulator/).
2. Choose an initial rhythm and hemodynamic stability (**Stabil** / **Tidak Stabil**) in **1. Konfigurasi Skenario**, then click **Muat Skenario**.
3. Toggle **Audio Monitor** in the top bar if you want QRS beep and shock sounds.
4. Observe the ECG waveform, vitals, and clinical presentation, then perform interventions or advance simulation time (**+1m**) in **2. Kontrol Waktu & Intervensi**.
5. Review the color-coded feedback in **Log Klinis & Catatan Edukasi**, and click **Reset Simulasi** anytime to start over.

## Run Locally

Because the entire simulator is self-contained in a single `index.html` file with zero external dependencies or build steps:

```bash
git clone https://github.com/ricozumab/arrhythmia-lab-simulator.git
cd arrhythmia-lab-simulator
```

Open `index.html` directly in any modern browser, or serve it locally:

```bash
python3 -m http.server 8000
```

## Tech Stack

- **HTML5 / CSS3 / Vanilla JavaScript** (single-file architecture, responsive CSS Grid layout)
- **HTML5 Canvas API** (real-time ECG waveform rendering)
- **Web Audio API** (synthesized monitor tones)
- Hosted on **GitHub Pages**

## Project Structure

```text
arrhythmia-lab-simulator/
├── index.html   # Complete UI, styles, ECG renderer, physiology engine & ACLS logic
└── README.md    # Project documentation
```

## Educational Disclaimer

This simulator is an **educational model** intended solely for learning ECG rhythm patterns and ACLS intervention algorithms. It is **not** a medical device, does not predict real-world clinical outcomes, and uses simplified simulation timelines and probabilistic treatment responses. Do not use it for clinical diagnosis, monitoring, or patient care decisions.

## Author

Built by [@ricozumab](https://github.com/ricozumab).
