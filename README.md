# Optical Detector Design Tool

An interactive web-based simulator for PIN and APD (Avalanche Photodiode) optical detectors. Built for studying **EEE-4143: Optical Fiber Communication Systems & Networks (Topic 04 — Optical Detectors)**.

Plug in your detector parameters, see every quantity from the slides — cutoff wavelength, responsivity, photocurrent, shot/dark/thermal noise, SNR, NEP, optimum APD gain — computed live with formula references back to the lecture slides.

> **Live demo:** *(deploy via GitHub Pages — see below)*

---

## ✨ Why this exists

I built this while studying Topic 04 of EEE-4143. The slide deck has ~10 different formulas and several worked examples. Instead of grinding through them on paper, I wrote a tool that:

1. Implements every formula from the slides (cutoff, responsivity, SNR, NEP, M_opt, etc.)
2. Lets me sweep any parameter and watch the consequences in real time
3. Verifies my homework answers against the textbook examples (presets included)
4. Surfaces the *why* — which noise source dominates, when APD helps, when you're below the bandgap

If you're studying photodetectors, this is a fast way to build intuition.

---

## 🎯 Features

### Core calculations
| Output | Formula | Slide ref |
|---|---|---|
| Cutoff wavelength λ_c | `1.24 / E_g` | 7 |
| Responsivity R | `ηeλ / hc` | 9 |
| Primary photocurrent I_p | `R · P_in` | 9 |
| Photon rate r_p | `P_in / hν` | 8 |
| Shot noise i_S | `√(2eI_p B M² F(M))` | 25 |
| Bulk dark noise i_DB | `√(2eI_D B M² F(M))` | 26 |
| Surface dark noise i_DS | `√(2eI_L B)` | 26 |
| Thermal noise i_T | `√(4k_B T B / R_L)` | 27 |
| Total SNR | `(I_p M)² / Σi²` | 28 |
| NEP | `√(4k_B T / R_L) / R` | 32 |
| Optimum APD gain M_opt | `[(2eI_L + 4k_B T/R_L) / ex(I_p+I_D)]^(1/(x+2))` | 35 |
| APD responsivity | `M · R` | 20 |
| Noise figure F(M) | `M^x` | 25 |

### Interactive UI
- **PIN ↔ APD toggle** — switches mode, reveals APD-specific cards (M_opt, F(M), gain-in-dB, etc.)
- **Material presets** — Si, GaAs, InGaAs, Ge — auto-fills bandgap, dark currents, ionization exponent
- **Live calculation** — every input change instantly re-runs all formulas and redraws charts
- **Smart unit formatting** — nA, μA, pW, etc., auto-selected by magnitude
- **Formula display** on every output card — see the equation that produced the number
- **Slide references** on every card — find the source in your notes
- **Regime detection** — tells you whether you're shot-noise limited or thermal-noise limited
- **Out-of-cutoff warning** — flags when λ > λ_c

### Visualizations
1. **Responsivity vs Wavelength** — ideal vs typical curve, with cutoff drop and current λ marker
2. **Noise Composition** — doughnut chart showing the mean-square noise share
3. **Noise Budget Breakdown** — RMS values + percentage bars for all 4 noise sources
4. **SNR vs Optical Power** — log-scale sweep showing PIN and APD on the same axes, with your current operating point pinned

### Built-in textbook examples (one click)
- **Slide 29 preset** — InGaAs PIN, 1300 nm, 300 nW, validates the textbook SNR = 23.9 dB
- **Slide 36 preset** — Si APD, 900 nm, finds M_opt ≈ 42, SNR ≈ 28.2 dB
- **Low-light receiver** — APD configured for a very weak signal scenario
- **Reset** — back to default values

---

## 🚀 Getting started

This is a **single HTML file** with no build step. Three ways to use it:

### Option 1 — Open locally
```bash
git clone https://github.com/<your-username>/optical-detector-tool.git
cd optical-detector-tool
# Just open index.html in any modern browser
open index.html      # macOS
xdg-open index.html  # Linux
start index.html     # Windows
```

### Option 2 — GitHub Pages (recommended for sharing)
1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Source: **Deploy from a branch** → **main** → **/ (root)** → Save
4. Tool is live at `https://<your-username>.github.io/optical-detector-tool/`

### Option 3 — Any static host
Drop `index.html` on Netlify, Vercel, Cloudflare Pages, or any web server.

---

## 🛠 Tech stack

Deliberately minimal — no framework, no toolchain.

- **HTML / CSS / JS** — vanilla, single file
- **Chart.js 4.4** — via CDN, for the three plots
- **Google Fonts** — Instrument Serif, JetBrains Mono, Inter

Why no React/Vue/etc.? Because this should load in <1 s, run offline once cached, and be trivially forkable for anyone learning frontend.

---

## 📐 Project structure

```
optical-detector-tool/
├── index.html       ← the entire app (HTML + CSS + JS)
└── README.md        ← this file
```

That's it. One file. ~900 lines.

---

## ✏️ Editing & extending

### Change material defaults
Edit the `MATERIALS` object in `<script>`:
```js
const MATERIALS = {
  Si:     { Eg: 1.12, ID: 1,   IL: 0.5, x: 0.3 },
  GaAs:   { Eg: 1.43, ID: 2,   IL: 1,   x: 0.5 },
  InGaAs: { Eg: 0.75, ID: 4,   IL: 2,   x: 0.7 },
  Ge:     { Eg: 0.67, ID: 50,  IL: 10,  x: 1.0 }
};
```
(ID and IL are in nA. x is the ionization exponent — see slide 25.)

### Add a new preset
Find the `presets` object inside `applyPreset()` and add an entry. Then add a button in the Quick Presets section of the HTML with `data-preset="yourname"`.

### Add a new output card
1. Drop a `<div class="card">…</div>` into the `.output-grid` in HTML
2. In `updateCards()`, write the computed value into the new element's innerHTML
3. Add the corresponding calculation inside `computeAll()`

### Change the theme
All colors are CSS variables at the top of `<style>`:
```css
:root {
  --bg: #0a0e14;
  --accent: #22d3ee;     /* PIN cyan */
  --amber: #fbbf24;      /* APD amber */
  /* ... */
}
```
Swap these for a light theme, a different palette, anything.

### Add a new noise source
Inside `computeAll()`, compute the mean-square value, add it to `total_n2`, push it into the `noise` return object, and add a row in `updateNoiseRows()` with a color.

---

## 🧪 Validating against the slides

The defaults reproduce the worked example from **Slide 29** (InGaAs PIN, 1300 nm, 300 nW, 20 MHz BW, R_L = 1 kΩ, T = 293 K). You should see:

| Quantity | Slide value | Tool output |
|---|---|---|
| I_p | 0.282 μA | ≈ 0.282 μA |
| Shot noise (rms) | 1.34 nA | ≈ 1.34 nA |
| Bulk dark (rms) | 0.16 nA | ≈ 0.16 nA |
| Surface dark (rms) | 0.08 nA | ≈ 0.08 nA |
| Thermal (rms) | 18 nA | ≈ 18 nA |
| SNR | 23.9 dB | ≈ 23.9 dB |

Switch to the **Slide 36 APD preset** and you should see M_opt ≈ 42, SNR ≈ 28.2 dB.

If you spot a discrepancy, please open an issue — it's probably a unit bug, and I want to fix it.

---

## 📚 Source material

All formulas and example problems come from:

- Senior, J. M. — *Optical Fiber Communications: Principles and Practice* (3rd ed.)
- Keiser, G. — *Optical Fiber Communications* (4th ed.)
- EEE-4143 lecture slides by **Dr. Abul Kalam Azad**, Professor, EEE, University of Dhaka

Slide references in the UI map directly to the lecture deck for Topic 04.

---

## 🗺 Possible extensions

Ideas if you want to fork and expand:
- Add an **amplifier noise model** (op-amp current/voltage noise)
- Sweep multiplication factor M and plot SNR(M) curve to *visually* find M_opt
- Add **eye diagram** simulation for digital optical receivers
- BER (bit error rate) calculator from SNR
- Wavelength-dependent quantum efficiency curves loaded from datasheets
- Export current configuration to a shareable URL or PDF report

---

## 📄 License

MIT — do whatever you want. If it helps you ace your photonics exam, even better.

---

## 🤝 Contributing

PRs welcome. If you find a formula bug, please reference the textbook page or slide number in your PR description so it's easy to verify.

---

*Built while studying for an EEE-4143 semester exam. Hope it helps someone else too.*
