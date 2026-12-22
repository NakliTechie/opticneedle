<h1 align="center">OpticNeedle</h1>

<p align="center">
  <strong>OpticNeedle optically reads audio directly from vinyl record grooves using a phone camera — 100% deterministic CV + DSP in your browser, with zero AI models, zero build step, and zero server.</strong>
</p>

<p align="center">
  <a href="https://naklitechie.github.io/opticneedle/"><img alt="Live Demo" src="https://img.shields.io/badge/demo-naklitechie.github.io%2Fopticneedle-0284c7?style=flat-square"/></a>
  <img alt="Zero AI" src="https://img.shields.io/badge/runtime-100%25%20deterministic%20DSP-15803d?style=flat-square"/>
  <img alt="License MIT" src="https://img.shields.io/badge/license-MIT-334155?style=flat-square"/>
</p>

<p align="center">
  <img src="docs/pipeline-and-rig.svg" alt="OpticNeedle 4-stage optical groove pipeline and Vinyl + Lazy Susan physical field test rig"/>
</p>

## Try it now

Open the live HTTPS page on your phone or laptop (HTTPS enables rear live-camera access):

- **Live page:** https://naklitechie.github.io/opticneedle/
- **Local run:** `python3 -m http.server 8770` and open `http://127.0.0.1:8770/`

On first load, OpticNeedle generates a synthetic macro vinyl groove modulated with an A-major chord (plus a **Synth Spin (2s)** arpeggio demo) so you can hear pixel-to-audio decoding immediately without a physical record.

## What it does

1. **Macro Capture:** Reads a live rear-camera stream (`getUserMedia`), a recorded 60 fps macro video, or a single 48 MP macro still.
2. **Slit-Scan Stitching (`Δx`):** Uses 1D normalized cross-correlation between consecutive frames to measure exact groove motion — works even when spinning a record slowly and unevenly by hand.
3. **Sub-Pixel Groove Tracker (`y(x)`):** Traces a single groove centerline column by column using 3-point parabolic interpolation (dark trough, bright specular ridge, or center-of-mass mode).
4. **Vinyl-to-Audio DSP:** Removes DC tilt, resamples stitched pixel columns to 44.1 kHz via linear groove speed (`v = 2π·r·RPM/60`), applies RIAA playback de-emphasis + high-pass filtering, and plays or exports `.wav`.

## How to test it (Vinyl + Lazy Susan rig)

1. **Raking side light (90% of the result):** Turn off overhead lights. Aim a desk lamp or a second phone's flashlight low across the grooves (**15–30° above the vinyl**) so one wall gleams bright silver and the opposite wall drops pitch black.
2. **Mount the phone rigidly:** Prop the phone on a stack of books or a mug **2–4 cm above the outer third of the record** (`r ≈ 10–12 cm`) with grooves running **horizontally** across the screen (`Tilt = 0°`). Do not hand-hold.
3. **Measure strip width:** Hold a ruler beside the vinyl for 2 seconds to check how many mm span the frame (typically **15–25 mm** in macro) and set **Captured Strip Width** and **Groove Radius** to match.
4. **Spin very slowly (~1/10th speed):** Turn the lazy Susan smoothly by hand at **~2–3 cm/s** (one full turn in ~20 s) so frames stay sharp with zero motion blur. Because stitching tracks pixel shift `Δx`, slow spinning still plays back at normal pitch.
5. **Lock & scan:** Tap **Live Camera**, verify Panel 2 shows crisp horizontal stripes with the cyan trace hugging one stripe (narrow **Strip Height** to 24–32 px or toggle **Tracker Mode** if it jumps), then tap **Start Scan** → turn 5–10 s → **Stop & Decode** → **Play Groove Audio**.
6. **iOS macro tip:** If Safari's live camera stays on the wide lens and will not focus at 3 cm, record a 5–10 s 1080p/4K 60 fps macro clip in the native Camera app (lock focus, drag exposure slightly down) and open it with the **Video** button.

## Physical limits

- **Audio bandwidth:** A phone macro lens (~15 µm/pixel, ~2–3 µm with sub-pixel tracking) recovers bass and midrange (~2–4 kHz, recognizable AM-radio quality). Treble above ~6 kHz is sub-micron and needs a clip-on microscope lens or high-DPI flatbed scan.
- **Why not one whole-vinyl photo:** A 48 MP shot of a full 30 cm LP is ~50 µm/pixel (1.4 px per groove), too coarse to resolve 5–40 µm wiggles; macro slit-scan solves this cleanly with 0 MB saved in Live Camera mode.

## License

MIT
