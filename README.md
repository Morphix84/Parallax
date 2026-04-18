# Parallax — Webcam Head-Tracked 3D

A single-file browser demo. Your webcam tracks your head, and a 3D scene is
re-rendered every frame with **off-axis (head-coupled) perspective projection**
so your monitor feels like a window into a virtual room. Move left / right /
up / down / forward / back and the scene parallaxes accordingly.

Everything is in `index.html` — no build step, no npm install.

## Launch

`getUserMedia` and ES modules require a real `http(s)` origin, so you can't
just double-click the file. From this directory (`E:\Github\Parallax`), run
**any one** of these and leave it running:

```bash
# Windows (Python ships via py launcher)
py -m http.server 8000

# Anywhere with Python on PATH
python -m http.server 8000

# Anywhere with Node
npx --yes serve . -l 8000
```

Then open **<http://localhost:8000>** in Chrome, Edge, or Firefox.

1. Click **Enable Webcam & Start** and grant camera permission.
2. After about a second the webcam preview appears in the bottom-right with
   cyan dots on your eyes, and the scene starts responding to your head.
3. Press **F** for fullscreen — the illusion is dramatically stronger when the
   window chrome isn't fighting the effect.
4. Sit in your natural posture facing the screen and press **C** to recalibrate
   that pose as "centered".

## Controls

| Key | Action |
| --- | --- |
| `C` | Recalibrate — make your current head pose the reference "centered" pose. |
| `D` | Toggle debug HUD (head position, calibration state). |
| `P` | Toggle the webcam preview panel. |
| `F` | Toggle fullscreen. |

## How it works

- **Head tracking:** MediaPipe Face Detection (`@mediapipe/face_detection`
  classic "solutions" API) runs on the webcam video. Each frame yields six
  keypoints; we use the two eye keypoints. Their midpoint drives head X/Y, and
  the inter-ocular distance drives head Z (closer face = larger distance in the
  image).
- **Projection:** a manually-computed **off-axis** frustum, rebuilt every
  frame. The camera translates with your head but never rotates — that's what
  sells the "window into another world" illusion. Screen corners stay pinned
  to the same physical pixels no matter where your head is.
- **Scene:** Three.js box room with neon floor/ceiling grids, back-wall
  pillars, 26 floating cubes at varying depths, a hero torus-knot behind the
  screen plane, and two "poppers" (icosahedron + tetrahedron) that live *in
  front of* the screen plane for objects that stick out at you.

## Tips for a convincing effect

1. **Fullscreen** — the browser window frame ruins the illusion; hit `F`.
2. **Calibrate** (`C`) while sitting relaxed and facing the screen squarely.
   All parallax is measured as *deviation* from whatever pose was active at
   calibration time.
3. **Move slowly at first.** The math assumes your eyes are where the tracker
   thinks they are; gentle leans beat violent swings.
4. **Close one eye.** The illusion is computed for a single viewpoint — giving
   it two real eyes to fool (with their own binocular depth cues) dilutes the
   effect. Same trick Johnny Lee used in the classic Wii-remote demo.
5. The virtual window's world-space size is a best-guess for a typical ~24"
   monitor. If the parallax feels too strong or too weak, tweak `screenH`
   near the top of the module in `index.html`.

## Troubleshooting

**"dbg is not a function"** on start — caused by an Emscripten quirk in
MediaPipe's Tasks Vision WASM. This build uses the older classic "solutions"
API instead to sidestep the bug. If you still see the error, you're running a
cached older `index.html` — **hard-refresh with Ctrl+Shift+R** (or open
DevTools → Network → tick *Disable cache* → reload).

**Webcam light is on but nothing parallaxes** — check DevTools Console.
Expected logs on a good boot:

```
[parallax] creating FaceDetection...
[parallax] FaceDetection ready.
```

If you see repeated `faceDetection.send failed` errors, paste the message to
see which field shape MediaPipe is returning in your version.

**"Couldn't start"** — the status modal echoes the underlying error. Usually
means either (a) the page is loaded over `file://` instead of `http://` (use
the server commands above), or (b) webcam permission was denied (check the
browser's site-permissions panel and re-allow the camera).

**Laggy parallax** — the `short` face model is already the fast one. If it's
still slow, reduce webcam resolution in `initWebcam()` from 640×480 to
320×240.

## Privacy

All processing is local. The webcam stream is only read by the in-page
MediaPipe instance — nothing is uploaded. Outbound network calls go only to
public CDNs (`cdn.jsdelivr.net`) to load Three.js and the MediaPipe Face
Detection model/WASM; no telemetry, no analytics.
