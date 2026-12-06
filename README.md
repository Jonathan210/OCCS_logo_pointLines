# Information Technology — 3D Point-Cloud Logo & QR Experience

An interactive WebGL point-cloud showcase built in a single HTML file (`index.html`) featuring the **Information Technology** department 3D logo, wrapped `Audiowide` 3D typography, falling binary code, an interactive topographic contour background, and a zoom-in scannable 3D QR code.

## Features

- **3D Point-Cloud Department Logo**: Loads and parses `Dept Logooooo.glb` directly in the browser, sampling 240,000 area-weighted surface points with procedural grain, rim highlights, and directional shading.
- **Always-Readable 3D Typography**: Renders `INFORMATION TECHNOLOGY` in `Audiowide` wrapped across two centered lines along the Y-axis, automatically keeping the text front-facing and unmirrored throughout 360° rotation.
- **Zoom-In 3D QR Code**: Scrolling or pinching in morphs the scene into a centered, high-contrast 3D point-cloud QR code (33×33 Version 4-M) linking to the [OC Computer Society Facebook page](https://web.facebook.com/oc.computersociety/?_rdc=1&_rdr#).
- **Falling Binary Rain**: Upright binary strings (`0000000`, `1111111`, `0101010`, `1010101`) drift down from the top of the screen with gravity and gentle sway.
- **Interactive Topographic Background**: A real-time Marching Squares contour map behind the WebGL scene that warps around your cursor, emits shockwave ripples on tap/click, and pans with camera rotation and zoom.
- **Pop-up Rotation & Music Controls**:
  - Pop-up rotation menu beside the music button to stop/start auto-rotation and adjust speed (`0.0×` – `2.0×`).
  - Manual music toggle (`♪ Tap to play music`) with autoplay disabled.

## Controls

| Input | Action |
| --- | --- |
| **Drag** | Spin the 3D scene |
| **Scroll / Pinch** | Zoom in to reveal the 3D QR code |
| **Tap / Click** | Scatter falling binary & emit topographic ripples |
| **Pointer Move** | Warp the background topographic contours |
| **Spacebar** | Pause / resume animation |
| **Device Tilt** | Shift falling binary gravity (on supported mobile devices) |

## Project Structure

```text
├── index.html                                           # WebGL point-cloud renderer, topo canvas, and UI
├── Dept Logooooo.glb                                    # 3D department logo model
├── OCCS Logo 2026.png                                   # Page favicon
├── JAY-Z - Empire State Of Mind ft. Alicia Keys.mp3     # Background audio track
└── README.md
```

## Running Locally

Because the page loads `Dept Logooooo.glb` via `fetch()`, opening `index.html` directly over `file://` will be blocked by browser CORS policies. Serve the folder over a local HTTP server instead:

```bash
# Python 3
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser (or use the **Live Server** extension in VS Code).
