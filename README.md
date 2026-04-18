# Parallax — Webcam Head-Tracked 3D

A single-file browser demo: your webcam tracks your head, and the 3D scene
updates with **off-axis (head-coupled) perspective projection** so the screen
behaves like a window into a virtual room. Move left / right / up / down /
forward / back and the scene parallaxes appropriately.

## Run it

`getUserMedia` and ES modules require a real `http(s)` origin — you can't just
double-click the file. Pick any of these:

```bash
# Python 3 (ships with Windows via py launcher)
py -m http.server 8000

# Node
npx --yes serve .

# PowerShell one-liner (Python)
python -m http.server 8000
```

Then open <http://localhost:8000> in Chrome / Edge / Firefox and click
**Enable Webcam & Start**. Grant camera permission when prompted.

## How it works

- **Head tracking:** MediaPipe Tasks Vision `FaceLandmarker` running on the
  webcam video. We read three landmarks (left eye, right eye, nose). The
  midpoint gives head X/Y; the inter-ocular distance gives a depth estimate.
- **Projection:** a manually-computed *off-axis* frustum whose skew is
  recomputed every frame so the screen corners stay pinned to the same
  physical pixels. The camera translates with your head but does **not**
  rotate — that's what sells the "window into a world" illusion.
- **Scene:** Three.js box room with neon grids + floating cubes at various
  depths, a hero torus-knot behind the screen plane, and two "poppers" that
  live *in front of* the screen plane (positive Z).

## Controls

| Key | Action |
| --- | --- |
| `C` | Recalibrate — set your current pose as the centered/reference pose. Do this when you're sitting comfortably facing the screen. |
| `D` | Toggle debug HUD (head position, calibration, screen size). |
| `P` | Toggle webcam preview overlay. |
| `F` | Toggle fullscreen (illusion is strongest in fullscreen). |

## Tips for a convincing effect

1. **Fullscreen** — edges of the window break the illusion; `F` for fullscreen.
2. **Calibrate** (`C`) while sitting in your natural posture, looking straight at
   the screen. All parallax is measured as *deviation* from that pose.
3. **Move slowly at first** — the effect only works if your eyes are where the
   math thinks they are. Lean a few inches side-to-side, not violent swings.
4. **Close one eye** — the illusion is computed for a single viewpoint, so it's
   strongest when you give it only one eye to fool (just like the classic
   Johnny-Lee Wii-remote demo).
5. The `screenW` / `screenH` values are a best-guess assuming a typical
   ~24" monitor. If the effect feels too strong or too weak, tweak `screenH`
   near the top of the script.

## Privacy

All processing is local — the webcam stream is only read by MediaPipe running
in-page. Nothing is uploaded. The only network calls are loading Three.js and
the MediaPipe model/WASM from public CDNs.
