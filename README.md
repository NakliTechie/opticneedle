# OpticNeedle

**OpticNeedle optically reads audio waveforms directly from a photograph of a vinyl record's grooves — 100% locally in the browser with zero AI models, zero build step, and zero server.**

## Run

Open [index.html](index.html) directly in Chrome or Safari (or serve locally):

```sh
python3 -m http.server 8770
# open http://127.0.0.1:8770/
```

On first open, OpticNeedle loads a synthetic macro vinyl groove modulated with an A-major chord so you can verify sub-pixel groove tracking and WebAudio playback immediately. Tap **Take / Open Vinyl Photo** to load a real macro shot (use angled LED light so groove walls form bright/dark specular bands).

## How it works

1. **Rectify strip:** Crops a selectable horizontal or tilted band from the photo.
2. **Sub-pixel groove tracker:** Traces the groove centerline `y(x)` column by column using 3-point parabolic interpolation (dark trough, bright specular ridge, or center-of-mass mode).
3. **Vinyl-to-audio DSP:** Removes DC tilt, resamples pixel columns to 44.1 kHz using linear groove speed (`v = 2π·r·RPM/60`), applies RIAA de-emphasis + high-pass filtering, and plays or exports `.wav`.

## Physical limits

- An iPhone macro lens (~15 µm/pixel, ~2–3 µm with sub-pixel tracking) recovers bass and midrange (~2–4 kHz, AM-radio quality). High-frequency treble (>6 kHz) is sub-micron and requires a clip-on microscope lens or flatbed high-DPI scan.
- A single 1–2 cm macro frame covers a fraction of a second of one groove; multi-second playback requires full-record polar unwrapping or multi-groove spiral stitching (planned).

## License

MIT
