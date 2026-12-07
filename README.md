# Lowbar

An ultra-lightweight, zero-install smart trainer dashboard that sits at the bottom of your screen, under whatever you're watching.

- **No install, no GPU:** one HTML file, plain JavaScript, no frameworks.
- **Web Bluetooth:** connects straight to FTMS smart trainers (most current Wahoo, Tacx, Elite, Saris, JetBlack and Zwift Hub units) and Bluetooth heart rate straps.
- **ERG workouts:** presets plus a plain-text format (`10m 55%`, `8m 50-75%`, `4x(3m 115%, 3m 50%)`, `5m 210w`).
- **GPX climbs:** load a route; the gradient is sent to the trainer with an adjustable difficulty, and virtual speed/distance follow the real gradient.
- **Pop-out:** floats the bar above other windows via Document Picture-in-Picture (Chrome/Edge 116+).
- **Simulated trainer** for trying it without hardware, and **.tcx export** for Strava, Garmin Connect, TrainingPeaks or intervals.icu.

## Use it

Open `index.html` in Chrome or Edge (Windows, macOS, ChromeOS, Android), or the hosted GitHub Pages site. Web Bluetooth needs `https://` or a local file; Safari, Firefox and iOS browsers don't support it.

Keys: <kbd>Space</kbd> start/pause · <kbd>↑</kbd>/<kbd>↓</kbd> harder/easier · <kbd>→</kbd> skip interval · <kbd>S</kbd> setup · <kbd>P</kbd> pop out.
