<div align="center">

# xync studio · Reference

![Schema](https://img.shields.io/badge/schemaVersion-1-8b5cf6?style=flat-square&labelColor=1b1c21)
![Units](https://img.shields.io/badge/units-metres%20%C2%B7%20degrees-3ecf8e?style=flat-square&labelColor=1b1c21)
![Frame](https://img.shields.io/badge/world-right--handed%2C%20Y%20up-f2b54a?style=flat-square&labelColor=1b1c21)
![API](https://img.shields.io/badge/local%20API-planned-8d909a?style=flat-square&labelColor=1b1c21)

[Coordinates](#coordinate-system) · [Project file](#project-file-xyncjson) · [Objects](#object-fields) · [Camera](#shot-camera) · [Grid & guides](#grid-guides-and-dimensions) · [Layers](#layers-and-exports) · [Image JSON](#image-json) · [Video JSON](#video-json) · [Prompt](#prompt-format) · [Audit](#scene-audit) · [Templates](#templates) · [Timeline](#timeline) · [Models](#model-sources) · [Pipeline](#analysis-pipeline-planned) · [API](#local-api-planned)

← [Back to README](../README.md)

</div>

---

## Coordinate system

| Axis | Direction | Colour in viewport |
|:-:|---|:-:|
| **X** | Right | ![](https://img.shields.io/badge/X-f07178?style=flat-square) |
| **Y** | Up (elevation) | ![](https://img.shields.io/badge/Y-7ad97a?style=flat-square) |
| **Z** | Toward the default camera; the scene lies at negative Z | ![](https://img.shields.io/badge/Z-6aa8ff?style=flat-square) |

- World frame is right-handed, Y up. The camera looks along its local −Z.
- All distances are **metres**. Rotation is **yaw in degrees** around Y, range −180 to 180.
- An object's **Y is its base**, not its centre. A box with `y: 0, h: 1.9` stands on the floor and is 1.9 m tall.
- Size is `w` (along local X), `h` (Y), `d` (local Z), applied before yaw.

---

## Project file (`.xync.json`)

Saved with **Save**, opened with **Open**, autosaved to `localStorage` under `xync-studio-v1`, and copied by **Copy scene JSON**.

```json
{
  "schemaVersion": 1,
  "app": "xync-studio",
  "name": "Christmas Eve living room",
  "units": "m",
  "workspace": "image",
  "camera": {
    "position": [0.4, 2.1, 4.6],
    "target": [-0.6, 1.1, -4],
    "lensMm": 35,
    "aspect": "16:9"
  },
  "prompt": {
    "scene": "A cosy living room on Christmas Eve...",
    "style": "Photorealistic, cinematic...",
    "negative": "text, labels, watermarks..."
  },
  "objects": [
    {
      "id": "o3k9x2ab", "name": "Santa Claus",
      "desc": "Realistic Santa, red velvet costume, white beard",
      "x": 0, "y": 0, "z": -3,
      "w": 1.3, "h": 1.9, "d": 0.9, "r": 0,
      "c": "#c34f51", "prov": "predicted",
      "vis": true, "lock": false
    }
  ],
  "view": { "gridM": 1, "floorM": 30, "guide": "thirds", "showGrid": true, "dims": true, "keepOnFloor": true },
  "timeline": {
    "durationS": 8,
    "keys": [
      { "t": 0, "cam": { "p": [0.4, 2.1, 4.6], "q": [-0.6, 1.1, -4] },
        "objs": { "o3k9x2ab": { "x": 0, "y": 0, "z": -3, "w": 1.3, "h": 1.9, "d": 0.9, "r": 0, "vis": true } } }
    ]
  }
}
```

Values above are illustrative, not a measured scene.

**Validation on open**

| Rule | Behaviour |
|---|---|
| File over 50 MB | Rejected |
| More than 500 objects | Extra objects dropped |
| `x y z w h d r` not finite or above 100 000 | Object dropped |
| `w h d` ≤ 0 | Object dropped |
| `c` not `#rrggbb` | Replaced with `#9b83d5` |
| Unknown `prov` | Set to `unknown` |
| No valid object left | Open fails with a message |
| Reference image | Never stored in the file |

---

## Object fields

| Field | Type | Meaning |
|---|---|---|
| `id` | string | Stable ID linking timeline keys to the object |
| `name` | string ≤ 120 | Label in the viewport, legend and prompt |
| `desc` | string ≤ 2000 | What the AI should render in place of the box |
| `kind` | enum | Low-poly shape, below. Missing or unknown values are guessed from the name |
| `x` `y` `z` | number, m | Base-centre position |
| `w` `h` `d` | number, m, ≥ 0.05 | Width, height, depth |
| `r` | number, ° | Yaw |
| `c` | hex | Proxy colour, also its semantic ID colour |
| `prov` | enum | Measurement provenance, below |
| `vis` | bool | Hidden objects are left out of renders and the prompt |
| `lock` | bool | Locked objects cannot be moved or edited |

### Measurement provenance

| Value | Badge | Meaning |
|---|---|---|
| `verified` | ![](https://img.shields.io/badge/User--verified-3ecf8e?style=flat-square) | Measured by you (tape, known reference). Marked *(measured)* in the prompt |
| `derived` | ![](https://img.shields.io/badge/Geometry--derived-8b5cf6?style=flat-square) | Calculated from calibrated camera geometry |
| `predicted` | ![](https://img.shields.io/badge/Model--predicted-f2b54a?style=flat-square) | Estimated by an AI model, not verified |
| `unknown` | ![](https://img.shields.io/badge/Unknown-5e616b?style=flat-square) | Placeholder size |

AI predictions are never labelled verified.

### Shapes and facing

Each shape is built in a unit box (x and z from −0.5 to 0.5, y from 0 to 1) with its **front toward local +Z**, then scaled to the object's W × H × D. Sizes and measurements always use the full box.

| `kind` | Parts | Has a front |
|---|---|:-:|
| `person` | Legs, feet pointing forward, torso, arms, head with an eye band and nose on the face side | ✓ |
| `seated` | Person sitting: shins and feet at the front, thighs forward, upright torso at the back, forearms reaching forward, head with face. Chosen when a person's description says *seated* or *sitting* | ✓ |

Person, seated person and car are built from the object's real size in metres, so heads stay human-sized and wheels stay round at any W × H × D.
| `car` | Body, cabin, windscreen and windows, 4 wheels, headlights at the front, red tail lights at the back | ✓ |
| `chair` · `sofa` · `bench` | Seat, legs, backrest at the back, armrests (sofa) | ✓ |
| `door` · `wall` · `building` · `shelf` · `screen` · `fireplace` · `box` | Panels, handle, baseboard, window grid and lit shopfronts, shelves, screen face, lit fire opening, front panel | ✓ |
| `tree` · `xmas` · `lamp` · `table` · `bottle` · `plinth` · `gifts` | Trunk and canopy, stacked cones and star, pole and glowing shade, top and legs, body and neck, column, stacked boxes | no |

**Name guessing**: `christmas tree` → xmas · `armchair, sofa` → sofa · `lamp, lantern` → lamp · `person, pedestrian, santa, man, woman, girl…` → person (→ seated if the description says seated or sitting) · `car, sedan, suv, taxi, van` → car · `bench` · `door` · `building, facade` → building · `wall, backdrop` → wall · `shelf, bookcase` · `monitor, screen, tv` → screen · `bottle, vase, perfume` → bottle · `pedestal, plinth, column` → plinth · `fireplace` · `present, gift` → gifts · `table, desk` → table · `chair, stool` → chair · `tree, plant` → tree · anything else → box.

**Facing** is the angle between the object's front and the direction back toward the shot camera, on the floor plan:

| Angle | Label |
|:-:|---|
| under 25° | facing the camera |
| 25° to 65° | three-quarter view, facing screen-left / right |
| 65° to 115° | in profile, facing screen-left / right |
| 115° to 155° | turned away toward screen-left / right |
| over 155° | facing away from the camera |

A purple floor arrow marks each front (toggle *Show front arrows*). It appears in the viewport and the reference board, not in the depth or semantic maps. Image JSON objects carry `shape` and `facing: { label, angleDeg }`; Video JSON `cast` carries `shape`.

### Proxy library sizes

| Proxy | W × H × D (m) | Proxy | W × H × D (m) |
|---|---|---|---|
| Person | 0.5 × 1.75 × 0.3 | Sofa | 2.1 × 0.85 × 0.9 |
| Car | 1.82 × 1.48 × 4.65 | Lamp | 0.4 × 1.6 × 0.4 |
| Tree | 2 × 4 × 2 | Door | 0.9 × 2.1 × 0.1 |
| Chair | 0.55 × 0.9 × 0.55 | Wall | 4 × 2.7 × 0.15 |
| Table | 1.6 × 0.75 × 0.9 | Box | 1 × 1 × 1 |
| Bench | 1.8 × 0.85 × 0.6 | Screen | 0.62 × 0.45 × 0.18 |

New proxies appear at the camera's aim point.

---

## Shot camera

| Setting | Range | Notes |
|---|---|---|
| Focal length | 14 to 135 mm | 36 mm film gauge across the longer side · presets 14, 24, 35, 50, 85, 135 |
| Position / aim | metres | Editable X Y Z for the camera and the point it looks at; eye height is kept ≥ 0.05 m |
| Readouts | live | Field of view H × V, eye height, tilt, heading, distance to aim point, sensor side |
| Aspect | 16:9 · 4:3 · 1:1 · 9:16 · 21:9 | Sets the export size: 1600 px wide |
| Clip | 0.05 to 80 m | Objects beyond 80 m are clipped |
| Safe areas | 90 % and 80 % | Action-safe (solid) and title-safe (dashed) |

| View | What you see |
|---|---|
| **Shot** | Through the shot camera, with the frame and a dimmed margin. Orbiting moves the shot camera |
| **Free** | An independent orbit camera; the shot camera's view cone is drawn. *Shot from view* copies this view into the shot camera |

### Field of view and focal length

```text
long side  = 36 mm
vFOV       = 2 · atan( (36 / max(aspect, 1)) / (2 · focal) )      landscape: 36 mm is the width
hFOV       = 2 · atan( tan(vFOV / 2) · aspect )
```

| Lens | 16:9 hFOV | 1:1 FOV | Typical use |
|:-:|:-:|:-:|---|
| 14 mm | 104° | 104° | Interiors, architecture |
| 24 mm | 74° | 74° | Wide environment |
| 35 mm | 54° | 54° | Natural, documentary |
| 50 mm | 40° | 40° | Close to human eye |
| 85 mm | 24° | 24° | Portrait, product |
| 135 mm | 15° | 15° | Compressed tele |

---

## Grid, guides and dimensions

| Setting | Options | Notes |
|---|---|---|
| Grid spacing | 25 cm · 50 cm · 1 m | Below 1 m a faint minor grid is added under the 1 m grid |
| Floor size | 10 · 20 · 30 · 60 m | Grid and axes scale with it |
| Frame guide | None · Thirds · Golden (0.382 / 0.618) · Centre · Diagonals | Drawn inside the shot frame only, never exported |
| Show floor grid | on / off | Also controls the grid in the reference board |
| Show dimensions | on / off | Purple W, H and D lines with metre readouts on the selected object, and `W×H×D m` on every label |
| Keep on floor | on / off | Clamps `y ≥ 0` for gizmo moves and typed values; turning it on lifts objects that are below 0 |

**Per-object measurements** (inspector):

| Readout | How it is measured |
|---|---|
| To camera | Straight-line distance from the camera to the box centre |
| In frame | Area of the visible 2D box ÷ image area, from the 8 projected corners |
| Top at | `y + h` |
| Footprint · Volume | `w × d` · `w × h × d` |
| Nearest gap | Smallest floor-plan clearance to another visible object, using a separating-axis test on the rotated footprints (0 when touching or overlapping) |
| Imperial | `≈ ft′ in″` for W, H and D, rounded to the inch |

---

## Layers and exports

| Layer | Render | Use it for |
|---|---|---|
| **Composition** | Lit proxies, shadows, grid, labels | Layout reference, reference board |
| **Depth** | Grayscale, `1 − (depth − near) / (far − near)`, gamma 1.15; near/far fitted to visible objects (−0.4 m / +2 m) | Depth-conditioned generation |
| **Semantic** | Unlit flat object colours, floor `#3a3a3a`, background black | Segmentation-conditioned generation |

| Export | Size | Notes |
|---|---|---|
| Reference board | 1600 × (frame + legend) | Labels, slate `XYNC · CAM 01 · lens · aspect`, legend with size and XYZ |
| Depth map | 1600 × frame | Same camera as the board, pixel aligned |
| Semantic IDs | 1600 × frame | Same camera, pixel aligned |
| Storyboard | 1200 px boards | One board per key; your unkeyed edits are restored afterwards |
| Image JSON | text | See below |

On the hosted artifact, saving goes through the viewer's download prompt. If it is blocked, right-click an image and save it.

---

## Image JSON

**Export → Image JSON** describes the shot as data, for a pipeline, a ControlNet script or a model that takes structured input. Coordinates match the 1600 px wide reference board, depth and semantic PNGs.

```json
{
  "schemaVersion": 1,
  "kind": "xync.image-reference",
  "image": { "width": 1600, "height": 900, "aspect": "16:9", "pixelOrigin": "top-left, x right, y down",
             "files": { "board": "…-board.png", "depth": "…-depth.png", "semantic": "…-semantic.png" } },
  "units": { "length": "m", "angle": "deg", "area": "m2", "volume": "m3" },
  "camera": {
    "position": [3.1, 1.5, 0.4], "aimPoint": [-0.2, 0.85, -3.5],
    "lensMm": 50, "sensor": { "gaugeMm": 36, "side": "width" },
    "fovDeg": { "horizontal": 39.6, "vertical": 22.9 },
    "eyeHeightM": 1.5, "tiltDeg": -7, "headingDeg": -40, "distanceToAimM": 5.15,
    "intrinsics": { "fx": 2222.22, "fy": 2222.22, "cx": 800, "cy": 450, "K": [[2222.22, 0, 800], [0, 2222.22, 450], [0, 0, 1]] },
    "worldToCameraColumnMajor": [ "16 numbers" ]
  },
  "composition": { "guide": "thirds", "gridM": 1 },
  "depthMap": { "encoding": "8-bit grayscale, white = near, black = far", "nearM": 2.27, "farM": 8.18, "gamma": 1.15,
                "decode": "depthM = near + (far - near) * (1 - (v / 255) ^ (1 / 1.15))" },
  "semanticMap": { "background": "#000000", "floor": "#3a3a3a", "classes": [ { "index": 3, "name": "Monitor", "color": "#2b2d33" } ] },
  "prompt": { "scene": "…", "style": "…", "avoid": "…", "full": "…" },
  "objects": [ {
    "index": 3, "name": "Monitor", "description": "27-inch monitor…", "provenance": "verified", "measured": true,
    "world":  { "base": [0, 0.75, -3.05], "centre": [0, 0.98, -3.05], "sizeM": { "width": 0.62, "height": 0.45, "depth": 0.18 },
                "yawDeg": 0, "topM": 1.2, "footprintM2": 0.11, "volumeM3": 0.05, "footprintCorners": [[-0.31, -3.14], "…"] },
    "camera": { "centre": [-0.21, -0.06, -3.39], "depthM": 3.39, "distanceM": 3.39 },
    "image":  { "inFrame": true, "bbox": [472, 329, 861, 666], "bboxClipped": [472, 329, 861, 666], "centre": [661, 486],
                "coveragePct": 9.11, "cutByFrame": false, "region": "centre", "depthBand": "foreground" },
    "relations": [ { "a": "monitor-id", "b": "desk-id", "relation": "on top of", "centreDistanceM": 0.05, "gapM": 0 } ]
  } ],
  "relations": [ "…all pairs…" ],
  "audit": [ { "level": "info", "objectId": "…", "message": "Desk is cut by the frame edge" } ]
}
```

Values above are an illustrative excerpt from the Home office template.

| Field | Meaning |
|---|---|
| `intrinsics` | Pinhole model for the exported image: `fx = (W/2) / tan(hFOV/2)`, `fy = (H/2) / tan(vFOV/2)`, principal point at the image centre, square pixels |
| `worldToCameraColumnMajor` | 4 × 4 view matrix (Three.js order). Camera looks along −Z, Y up |
| `bbox` | `[x0, y0, x1, y1]` in pixels from the 8 box corners; may extend past the image. `bboxClipped` is clamped to it |
| `cutByFrame` | Part of the box is outside the image or behind the camera |
| `depthM` | Distance along the view axis, matching the depth PNG |
| `gapM` | Floor-plan clearance between the two footprints |

---

## Video JSON

**Timeline → Video JSON** (or **Export → Video JSON**) turns the keys into motion a video model can follow. Needs at least one key. Full example: [examples/christmas-video.json](examples/christmas-video.json).

| Field | Meaning |
|---|---|
| `video` | Duration, 24 fps, frame count, aspect, resolution (1280 on the long side), smoothstep interpolation, no cuts |
| `cast` | Every object with index, description, colour, size and provenance |
| `keyframes[]` | Per key: time, frame number, camera position, aim point, lens, eye height, heading, tilt, distance; every object's position, size, yaw and visibility |
| `segments[]` | Per gap between keys: frames, easing, the camera move and the object motion, plus a sentence. A hold is added before the first key and after the last if they don't touch 0 s and the end |
| `segments[].camera` | `dollyM` (+ in), `truckM` (+ right), `pedestalM` (+ up), `panDeg` (+ right), `tiltDeg` (+ up), measured from the camera at the segment start |
| `segments[].objects[]` | Only objects that change: `rightM`, `towardCameraM`, `riseM`, `turnDeg` (+ toward screen-right), size changes, appear / disappear |
| `prompt.full` | Timed video prompt: style, scene, cast with sizes, one line per segment, then *Avoid* |

Moves under 5 cm or 1° are ignored in the descriptions.

---

## Prompt format

Built live from the **shot camera**, in this order:

```text
Create an image. {style}
Scene: {scene}

Follow the attached spatial reference exactly. Replace every numbered proxy box ...

Camera: {lens} mm lens, {aspect} frame, eye height {m} m, tilted {°} down, {m} m from the point of interest, {hFOV}° horizontal field of view.

Objects, nearest first:
{n}. {name}: {desc}. {vertical} {horizontal} of frame, {band}, {m} m from camera. Size {w} × {h} × {d} m[, turned {r}°][ (measured)][; XYZ x, y, z].

Spatial relationships:
{A} sits on top of {B}.
{A} is {to the left of | to the right of | in front of | behind} {B}, {m} m gap between them.   (or: touching it)

Avoid: {negative}
```

| Term | Rule |
|---|---|
| Horizontal | Centre of the visible part of the box: x < −⅓ left, > ⅓ right, else centre |
| Vertical | Same point: y > 0.4 upper, < −0.4 lower, else omitted |
| Band | Distance across the nearest-to-farthest range: first third foreground, middle midground, last background |
| Out of frame | No part of the box is in the image: *outside the frame, keep it out of shot* |
| Support | An object whose base is within 3 cm of another's top, with overlapping footprints, *sits on top of* it |
| Relationships | Each object's nearest neighbour on the floor within 6 m, described from the camera's view, each pair once, with the real clearance |

---

## Scene audit

The **Audit** tab re-checks the scene on every change. The count on the tab shows errors plus warnings (red if any error, amber if any warning).

| Level | Check | Rule |
|:-:|---|---|
| ![](https://img.shields.io/badge/error-f25c5f?style=flat-square) | Intersection | Two visible boxes overlap by more than 1 cm on the floor plan and in height |
| ![](https://img.shields.io/badge/error-f25c5f?style=flat-square) | Below floor | `y < 0` |
| ![](https://img.shields.io/badge/error-f25c5f?style=flat-square) | Camera inside | The camera position is inside a box |
| ![](https://img.shields.io/badge/warning-f2b54a?style=flat-square) | No description | Empty description |
| ![](https://img.shields.io/badge/warning-f2b54a?style=flat-square) | Tiny in frame | Covers under 0.2 % of the image |
| ![](https://img.shields.io/badge/warning-f2b54a?style=flat-square) | Duplicate names | Two or more objects share a name |
| ![](https://img.shields.io/badge/warning-f2b54a?style=flat-square) | Camera at floor | Eye height under 0.1 m |
| ![](https://img.shields.io/badge/info-5e616b?style=flat-square) | Floating | `y > 2 cm` and nothing under it |
| ![](https://img.shields.io/badge/info-5e616b?style=flat-square) | Outside frame / cut by edge | From the projected 2D box |
| ![](https://img.shields.io/badge/info-5e616b?style=flat-square) | Unmeasured sizes | Objects marked Unknown or Model-predicted |
| ![](https://img.shields.io/badge/info-5e616b?style=flat-square) | Hidden objects | Left out of renders and the prompt |

---

## Templates

**Scene → Start from a template** replaces the objects, camera, lens, aspect and prompt fields. Undo brings your objects back.

| Template | Lens · aspect | Objects |
|---|:-:|---|
| Christmas Eve living room | 35 mm · 16:9 | Christmas tree, Santa Claus, fireplace, presents, armchair |
| City street at dusk | 28 mm · 16:9 | Sedan (4.65 m), pedestrian, street lamp (4.5 m), building facade (16 × 9 m), bench, plane tree |
| Perfume product shot | 85 mm · 1:1 | Pedestal (0.9 m), perfume bottle (7 × 14 × 5 cm) on top, backdrop, pampas vase |
| Home office portrait | 50 mm · 16:9 | Desk (0.75 m), seated person, monitor and desk lamp on the desk, bookshelf, window wall |

---

## Timeline

| Action | Behaviour |
|---|---|
| **Set key** (<kbd>K</kbd>) | Stores every object's transform and visibility plus the camera at the playhead; replaces a key within 0.02 s |
| **Delete key** | Removes the key within 0.05 s of the playhead |
| Scrub / play | Interpolates between the surrounding keys with smoothstep easing; yaw rounded to whole degrees; visibility steps |
| Edits | Not keyed until you press **Set key** |
| Duration | 1 to 600 s |

---

## Model sources

For the planned local engine. Download only from the official source, and check the licence, checkpoint access and CUDA support before use. Links were correct when written; confirm them before downloading.

| Model | Official source | Licence check |
|---|---|:-:|
| SAM 3.1 | [facebookresearch/sam3](https://github.com/facebookresearch/sam3) (confirm the 3.1 release) | ![](https://img.shields.io/badge/gated-f25c5f?style=flat-square) |
| SAM 3D Objects | [facebookresearch/sam-3d-objects](https://github.com/facebookresearch/sam-3d-objects) | ![](https://img.shields.io/badge/required-f2b54a?style=flat-square) |
| RAM++ | [xinyu1205/recognize-anything](https://github.com/xinyu1205/recognize-anything) | ![](https://img.shields.io/badge/required-f2b54a?style=flat-square) |
| Depth Anything | [DepthAnything/Depth-Anything-V2](https://github.com/DepthAnything/Depth-Anything-V2) | ![](https://img.shields.io/badge/varies%20by%20size-f2b54a?style=flat-square) |
| MoGe-2 | [microsoft/MoGe](https://github.com/microsoft/MoGe) | ![](https://img.shields.io/badge/required-f2b54a?style=flat-square) |
| Depth Pro | [apple/ml-depth-pro](https://github.com/apple/ml-depth-pro) (confirm a "2" release exists) | ![](https://img.shields.io/badge/required-f2b54a?style=flat-square) |
| UniDepth V2 | [lpiccinelli-eth/UniDepth](https://github.com/lpiccinelli-eth/UniDepth) | ![](https://img.shields.io/badge/required-f2b54a?style=flat-square) |
| PaddleOCR | [PaddlePaddle/PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) | ![](https://img.shields.io/badge/Apache--2.0-3ecf8e?style=flat-square) |
| DWPose | [IDEA-Research/DWPose](https://github.com/IDEA-Research/DWPose) | ![](https://img.shields.io/badge/required-f2b54a?style=flat-square) |

### Model packages

| Package | Contents |
|---|---|
| ![](https://img.shields.io/badge/Core-8b5cf6?style=flat-square) | Manual composer, PNG / JSON export (no model) |
| ![](https://img.shields.io/badge/Basic%20AI-8b5cf6?style=flat-square) | Depth Anything Small, OCR, lightweight detection |
| ![](https://img.shields.io/badge/Segmentation-f25c5f?style=flat-square) | SAM 3.1, required |
| ![](https://img.shields.io/badge/Metric%20geometry-f2b54a?style=flat-square) | MoGe-2, Depth Pro family, UniDepth candidates |
| ![](https://img.shields.io/badge/Advanced%20vision-8d909a?style=flat-square) | Optional quantized VLM |
| ![](https://img.shields.io/badge/Video-8d909a?style=flat-square) | Tracking and batch analysis |

---

## Analysis pipeline (planned)

```text
Import ─► RAM++ tags ─► SAM 3.1 masks ─► Depth ─► Metric geometry ─► Maths ─► Scene builder ─► (Reconstruction)
                                          │                            │
                                     OCR · Pose                 ground plane, OBB,
                                                               dimensions, uncertainty
```

| Stage | Output | Implementation |
|---|---|---|
| Import | RGB, EXIF, image hash | Decode, orient, keep the original, set the pixel frame |
| RAM++ | Tags and scores | Deduplicate; user can add prompts |
| SAM 3.1 | Instance masks, boxes, stable IDs | Required adapter; gated model and licence check |
| Depth | Relative map, valid mask | Depth Anything; kept separate from metric depth |
| Metric geometry | XYZ map, intrinsics, metric depth | MoGe-2 or a validated alternative; fit known anchors |
| Mathematics | Ground plane, oriented boxes, dimensions | RANSAC, robust filtering, calibrated projection, uncertainty |
| OCR / pose | Text polygons, joints | PaddleOCR, DWPose; editable |
| Scene builder | Smart objects | Map each instance to a proxy or cut-out |
| Reconstruction | 3D asset | SAM 3D Objects, scale aligned; optional |

```text
worldPoint  = cameraToWorld * [cameraPoint, 1]
scale       = knownLength / predictedLength
projection  = K * worldToCamera * worldPoint
```

Each measurement stores units, frame, intrinsics/extrinsics, source model, anchors, calibration residuals, timestamp and per-dimension uncertainty.

---

## Local API (planned)

| Method | Endpoint | Purpose |
|:-:|---|---|
| ![](https://img.shields.io/badge/GET-3ecf8e?style=flat-square) | `/v1/capabilities` | Device, VRAM, installed models, precision |
| ![](https://img.shields.io/badge/POST-8b5cf6?style=flat-square) | `/v1/assets` | Import an image, GLB or reference |
| ![](https://img.shields.io/badge/POST-8b5cf6?style=flat-square) | `/v1/jobs` | Start analysis, calibration or reconstruction; returns a job ID |
| ![](https://img.shields.io/badge/GET-3ecf8e?style=flat-square) | `/v1/jobs/{id}` | Status, progress, artifact IDs, error |
| ![](https://img.shields.io/badge/GET-3ecf8e?style=flat-square) | `/v1/jobs/{id}/events` | Server-sent progress events |
| ![](https://img.shields.io/badge/POST-8b5cf6?style=flat-square) | `/v1/jobs/{id}/cancel` | Cancel queued or running work |
| ![](https://img.shields.io/badge/POST-8b5cf6?style=flat-square) | `/v1/projects/{id}/save` | Atomic validated scene save |
| ![](https://img.shields.io/badge/POST-8b5cf6?style=flat-square) | `/v1/exports` | Render a camera and write the output manifest |

Job states: `queued → running → completed | failed | cancelled`. Structured errors cover OOM, missing checkpoint, unsupported GPU, invalid calibration and corrupt asset. No endless retries.

---

<div align="center"><sub>← <a href="../README.md">README</a></sub></div>
