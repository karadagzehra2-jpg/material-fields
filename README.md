# Material Fields — Parametric Proto-Twin

Zehra Karadağ · Istanbul Bilgi University · Experimental Workshop

A climate-responsive canopy whose strips snap straight and roll back by the material's own shape change (two-way shape-memory polymer on a bistable tape), with no motors, sensors or software. The page contains the research base, four lab experiments, the system loop, the possibility space, scenarios and a 1:1 walk-in experience.

**Live page:** https://karadagzehra2-jpg.github.io/material-fields/

## Update · 20 December 2026
Developed after the jury. The canopy (7.5 m beam, 3 columns, 22 + 22 strips), the materials and the climate model are unchanged.

- **05.1 · Gradient family (possibility space).** The same graded range of the strips' threshold (the same material, threshold and memory band) is laid out in six patterns over the 44 strips: uniform, centre → edges (the research layout), edges → centre, west → east, south → north and alternating. Six canopies grow side by side from one model. A shared time slider plays the morning. Each card shows the first strip out, all strips out, the growth time and its outcome class, and opens that pattern at 1:1.
- **09 · Playtest revision (in the twin).** The memory band is swept from 0 to 8 °C on an Ankara July day with passing clouds. At 1 °C each strip switches 9.3 times a day; at 3 °C, 6.5 times, which is 38 % fewer cloud switches. Above 4 °C there is no further gain, but the canopy rolls back later every evening (16:48 at 3 °C, 17:42 at 8 °C). Decision: 3 °C.
- **07 · The body at 1:1.**
  - **Raise a hand to the sun and it becomes a cloud.** This works on the webcam (wrist in the upper third of the image, hand open) and on Quest 3 (wrist above the head). On the desktop, hold C or the "Hold: cloud" button. The cloud is the model's own passing cloud (direct sun × 0.6, diffuse × 1.6), so the strips cool and the 3 °C memory band decides which ones stay out. A banner counts the strips that are held out only by the band.
  - **Point at a strip to ask it why it is out or rolled.** Point with the mouse, the webcam index fingertip, or a Quest index finger (the ray runs from the head through the fingertip). The answer gives the surface temperature, the strip's threshold, its place in the gradient and the temperature at which it rolls back.
- **06.1 · Beyond the canopy: other functions.** This section is linked from the opening slide and listed in the index. It uses the same rule (threshold → snap, memory band, graded property) and the same climate model:
  - **A breathing skin (interior / architecture).** Wood bilayer flaps open in dry air and seal themselves when humid air arrives. The threshold is 12 % MC, graded 11 → 13 % from top to bottom, with a 1.5 % band. The wood that failed as a sunshade in Istanbul becomes the function. Reference: HygroScope.
    - **Rain (what-if).** A button saturates the air (98 % RH, 3 °C cooler) for 2 h from the chosen hour. In Istanbul in July at 11:00, the open flaps all sealed 18 minutes later. This is a test, not climate data.
  - **A seat that grows its own shade (industrial design).** Five continuous tapes form the whole object: seat slat → backrest → arch → rolled tip. The seat, back and arch are passive GFRP tape bent into shape. Only the last 1.1 m carries the two-way SMP layer, at the pavilion's thresholds; it snaps forward over the sitter's head when the tape heats up. In Ankara in July it shades the sitter 52 % of the hot hours (88 % at 11:30).
- **In the 1:1 experience (07).** The old benches are replaced by three shade-growing seats beside the path ("Seats" and "Sit on the seat" views). A wall of wood flaps stands east of the pavilion ("Skin wall" view). The seat tips and the flaps run on the same rule and clock as the canopy. **☔ Rain** (button, R key, or the Quest panel) saturates the air while it is on. The flaps seal themselves within minutes, and the strips and the seat tips cool and roll back. A banner gives the live counts.
- The parameter table now lists the gradient pattern, the function and the visitor.

Tested in desktop Chrome, with simulated webcam input. The behaviour on a real webcam and on Quest 3 is still to be checked in the playtest.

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

## Update · 20 December 2026 (evening) · v5 two-decay strip

Jury and playtest feedback: in v4 the canopy rolls up in rain (cool, cloudy), so it offers no cover. v5 answers this with the research's own failure.

- **Two decays, one strip.** Each tape now has two active layers: the heat-memory SMP on top (heat softening, opens above its graded 40 → 50 °C threshold) and a 0.6 mm maple veneer underneath (moisture swelling). A strip is out if **either** layer says so; it rolls back only when it is cool **and** dry.
- **Wood threshold 28 % MC, band 2 %, lag ≈ 20 min** (Exp. 03 formulas: snap index ×44). 28 % sits above the highest moisture that humid air alone gives in the eight cities (EMC ≤ 27.0 %, London, December), so humid nights do not open it — only liquid water (fibre saturation ≈ 30 % MC) does. The wood that failed as a sunshade in Exp. 04 becomes the rain layer.
- **Checks (model):** the possibility map and the heat coverage are unchanged with the rain layer on (0 of 96 city-months change class). New scenario *Rain · v5*: Istanbul, October, shower 14:00–16:00, strip surface ≈ 20 °C. v4: 0 / 44 out. v5: 44 / 44 out at 14:46, back at 16:04.
- **In the 1:1 experience:** strips opened by the wood layer are drawn cyan, strips opened by heat orange; pointing at one tells you which layer holds it. ☔ Rain (R) or the Rain scenario shows it; the seats use the same two-layer rule; the skin wall is unchanged. Settings → "wood rain layer (v5)" turns it off for comparison.
- **Presentation updated:** hero, system loop, parameters, possibility map toggle, scenarios (Balanced · Extreme · Rain · Failure), hardware map (4th layer), iteration (v5 card), answer ("Two decays, one strip").
- **Stated honestly:** rain is a what-if (2 h saturated air, veneer at fibre saturation). Wood/polymer bilayers are lab-proven, but the two-layer tape is not yet built. Experiments 01–04 are unchanged.

## Update · 20 December 2026 (night) · 1:1 experience look

- **1:1 experience colours:** the point-cloud language stays as in the 13 December version; only the colours change, sampled from Zehra's reference images (indigo, cyan, ice blue, violet, pink, gold, brick). Each point takes its colour from the model: shade = cool (indigo → cyan), sun = warm (pink → gold → brick), layered like strata; trees and structure cool at the bottom, warmer higher up; canopy strips by surface temperature; wet wood layer and skin wall cyan. The thermal view is unchanged.
- **Skin wall moves when you visit it:** in a dry summer (e.g. Ankara July, wood 5–11 % MC all day) the skin stays fully open. The *Skin wall* button now jumps to Istanbul, July, 08:36, when the morning dries the wood and the 8 rows open one by one (08:50–11:10).
