# Material Fields — Parametric Proto-Twin

Zehra Karadağ · Istanbul Bilgi University · Experimental Workshop

A climate-responsive canopy whose strips snap straight and roll back by the material's own shape change (two-way shape-memory polymer on a bistable tape), with no motors, sensors or software. The page contains the research base, four lab experiments, the system loop, the possibility space, scenarios and a 1:1 walk-in experience.

**Live page:** https://karadagzehra2-jpg.github.io/material-fields/

## Page navigation
The page is a slide deck (16 slides): **← →** or the **‹ ›** buttons change slide, **Index** lists all slides, the bar at the bottom shows progress. Each slide has its own link (e.g. `#xp`, `#exp2`). On a phone the slides become one scrolling page. In slide 07 the arrow keys walk in the model, so use the buttons or PageUp / PageDown to change slide there.

## Navigation — section 07 *Stand under it*
| | Quest 3 (hands) | Desktop webcam (Start Camera) | Keyboard / controllers |
|---|---|---|---|
| Walk where you look | thumb + index pinch | thumb + index pinch | W / ↑ · trigger or left stick |
| Turn right | thumb + pinky pinch | thumb + pinky pinch | right stick |
| Turn left | thumb + ring pinch | thumb + ring pinch | right stick |
| Stop | release | release | — |

Buttons: **VR · Quest 3** (Enter VR), **Start Camera**, **Stop Camera**, **Reset Position**. Debug panel: XR session, hand tracking, active hand, active pinch, forward speed, rotation speed, scale, FPS.
In VR a panel at your left hip shows time, strip surface vs threshold, canopy out, sun/shade and the active gesture, with buttons −1 h · play/pause · +1 h · thermal · 1:70 model. Controllers: A = +1 h, B = thermal, X = play/pause, Y = 1:70 model.

## 1:70 scale — how it is applied
- Scale ratio `1 / 70`, reference person 1.70 m, eye height 1.60 m → `1.60 / 70 ≈ 0.02286` model units.
- The design is held as a **1:70 model** (`MODEL = 1/70`) inside a **root** group shown at `×70`, so for the visitor 1 scene unit = 1 m.
- The WebXR head pose (position and rotation) is used **as measured by Quest 3, in real metres**; it is never multiplied by 1/70, and eye height is never forced to a fixed value. Walking and turning move a rig (the "dolly") around the tracked head, so your real head movement is always preserved.
- **1:70 model** (panel or button) sets the root to `×1` and places the model in front of you at table height: you look at the 1:70 model at its real size.
- On the desktop (no headset) the eye is placed at 1.60 m.

## Gesture engine (same for Quest 3 and webcam)
Points used: wrist, middle knuckle, thumb tip, index tip, ring tip, pinky tip — from **WebXR joint poses** on Quest 3 and from **MediaPipe Hand Landmarker** (landmarks 0, 9, 4, 8, 16, 20) on the desktop.
Each thumb-to-finger distance is divided by the wrist → middle-knuckle length (hand-size normalised). Hysteresis: pinch on below **0.22**, off above **0.32**. Priority when several pinches are on: **walk > right > left**. A lost hand releases its gestures, so movement stops. Speed 1.2–1.3 m/s, turn 40°/s, both multiplied by frame time (frame-rate independent).
Automated gesture tests run on page load (open hand, three pinches, hysteresis, hand lost, priority); the result is shown in the debug panel ("gesture tests 7/7") and in the browser console.

## Publish with GitHub Pages
1. Create a public repository and upload `index.html` and `README.md` (no build step, no server; libraries load from fixed-version CDN links).
2. Settings → Pages → Branch `main`, folder `/ (root)` → Save. After 1–2 minutes the page is live over HTTPS.

## Test on Quest 3
1. Make sure hand tracking is switched on in the Quest settings.
2. Open the live link in the **Quest Browser**, go to the 3D view and press the VR button.
3. Put the controllers down; pinch thumb + index to walk, thumb + pinky to turn right, thumb + ring to turn left; release to stop. If no hands are seen after 6 s the debug panel says so (controllers still work).

**Status:** tested on desktop Chrome and with a simulated headset (mocked WebXR session with hand joints). **Not yet tested on a real Quest 3.**

Values in the climate model are simulated and indicative.
