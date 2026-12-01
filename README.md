# 3D ASCII Lily

> An interactive 3D ASCII art lily rendered on HTML5 Canvas with smooth wind physics, drifting petals, cinematic bloom lighting, background music, and multilingual floating whispers.

## Features
- **3D ASCII Flower**: Built from layered depth maps with real-time directional lighting, rim highlights, and smooth wind sway.
- **Wind-Blown Petals**: Small and large 3D ASCII petals drifting across the viewport with z-buffer depth sorting.
- **Multilingual Whispers**: Alternating *"I like you"* and *"I love you"* phrases in 30+ languages synchronized with the audio timeline.
- **Cross-Device Controls**: Full support for desktop mouse/keyboard and mobile touch gestures (pinch-to-zoom, pan, double-tap to replay).
- **Zero Dependencies**: Built entirely with vanilla HTML, CSS, and JavaScript.

## Project Structure
```text
├── index.html
├── style.css
├── script.js
└── audio/
    └── lily2.mp3
```

## Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/3d-ascii-lily.git
   cd 3d-ascii-lily
   ```

2. **Run locally**
   Open `index.html` using a local server (e.g., VS Code **Live Server**, `npx serve`, or Python's built-in server):
   ```bash
   python -m http.server 8000
   ```
   Then visit `http://localhost:8000` and tap/click the screen to start the bloom and music.

## Controls

| Action | Desktop | Mobile / Tablet |
| :--- | :--- | :--- |
| **Zoom In / Out** | Scroll wheel or `+` / `-` | Two-finger pinch or `+` / `-` buttons |
| **Pan** | Click & drag (when zoomed) | One-finger drag (when zoomed) |
| **Reset View** | `0` key | `1:1` button |
| **Toggle HD Mode** | `H` key | `HD` button |
| **Replay** | Double-click | Double-tap or `↻` button |

## Customization
Open `script.js` to tweak the visual parameters at the top of the file:
- `WIND_POWER` — Adjust breeze intensity.
- `GLOW` — Control bloom glow strength (`0.0` to `1.0`).
- `NIGHT` — Toggle midnight moonlight mode (`true` / `false`).
- `MUSIC` — Change the audio file path.

## License
This project is open source and available under the MIT License.
