<div align="center">

<img src="https://img.shields.io/badge/xync-studio-8b5cf6?style=for-the-badge&labelColor=0b0c0f" alt="xync studio" height="42">

### Spatial prompt studio for AI image and video generation

Lay out a scene in real metres, frame it with a camera, and export a reference board, depth map, semantic map, structured JSON and a ready-to-paste prompt, so image and video models keep your composition.

<br>

![Status](https://img.shields.io/badge/status-prototype-f2b54a?style=flat-square&labelColor=1b1c21)
![Version](https://img.shields.io/badge/version-0.1.0-8b5cf6?style=flat-square&labelColor=1b1c21)
![Mode](https://img.shields.io/badge/mode-manual%20%C2%B7%20offline%20engine-8d909a?style=flat-square&labelColor=1b1c21)
![Units](https://img.shields.io/badge/units-metres-3ecf8e?style=flat-square&labelColor=1b1c21)

![HTML5](https://img.shields.io/badge/HTML5-single%20file-E34F26?style=flat-square&logo=html5&logoColor=white&labelColor=1b1c21)
![JavaScript](https://img.shields.io/badge/JavaScript-ES%20modules-F7DF1E?style=flat-square&logo=javascript&logoColor=black&labelColor=1b1c21)
![Three.js](https://img.shields.io/badge/Three.js-r160-ffffff?style=flat-square&logo=threedotjs&logoColor=white&labelColor=1b1c21)
![WebGL](https://img.shields.io/badge/WebGL-2-990000?style=flat-square&logo=webgl&logoColor=white&labelColor=1b1c21)

![NVIDIA](https://img.shields.io/badge/target-RTX%205060%20Ti%2016%20GB-76B900?style=flat-square&logo=nvidia&logoColor=white&labelColor=1b1c21)
![CUDA](https://img.shields.io/badge/CUDA-Blackwell-76B900?style=flat-square&logo=nvidia&logoColor=white&labelColor=1b1c21)
![Windows](https://img.shields.io/badge/Windows-first-0078D6?style=flat-square&logo=windows&logoColor=white&labelColor=1b1c21)

[What it does](#what-it-does) · [Examples](#examples) · [Quick start](#quick-start) · [Features](#features) · [Exports](#exports) · [AI models](#ai-models) · [Hardware](#hardware-targets) · [Roadmap](#roadmap) · [Full reference](docs/REFERENCE.md)

</div>

---

## What it does

Image and video models are good at style and poor at layout. **xync studio** fixes the layout first:

1. **Place proxies.** Low-poly stand-ins (a person, a car, a sofa, Santa Claus) each have a real size in metres, a front, and a description for the AI.
2. **Frame the shot.** A camera with a real focal length and aspect ratio decides what is in frame, near or far, left or right, and which way each object faces.
3. **Export the reference.** The app renders a labelled reference board, a depth map and a semantic map from the same camera, and writes a prompt plus Image JSON or Video JSON that describe the layout in words and numbers.
4. **Generate.** Attach the maps to an image or video model with the prompt. The model replaces each proxy with the object described and keeps the composition.

> AI understands what is in the image. Mathematics measures. You direct. Generative AI renders.

---

## Examples

| # | Example | What it shows |
|:-:|---|---|
| 1 | [Templates](#1-built-in-templates) | The four built-in scenes as reference boards |
| 2 | [Reference pack](#2-reference-pack-board-depth-semantic) | Board, depth and semantic maps from one camera, pixel aligned |
| 3 | [Prompt and Image JSON](#3-generated-prompt-and-image-json) | The text prompt and per-object JSON written from the street scene |
| 4 | [Layout to image](#4-from-layout-to-generated-image) | Three layouts next to the images generated from them |
| 5 | [Timeline to video](#5-from-timeline-to-generated-video) | Keys on the timeline, Video JSON, and the clip generated from it |
| 6 | [Workspaces](#6-workspaces) | Scene 3D view and storyboard export |

All files used below live in [`docs/images`](docs/images), [`docs/examples`](docs/examples) and [`docs/video`](docs/video).

### 1. Built-in templates

Pick one from **Scene → Start from a template**. Each sets objects with real sizes, the camera, lens, aspect and prompt fields. The purple floor arrows mark each object's front.

<table>
<tr>
<td width="50%" valign="top"><img src="docs/images/example-xmas-board.png" alt="Christmas Eve living room template board: low-poly Christmas tree, fireplace, gift stack, Santa figure and armchair with object legend"><br><sub><b>Christmas Eve living room</b> · 35 mm · 16:9 · tree, fireplace, gifts, Santa, armchair</sub></td>
<td width="50%" valign="top"><img src="docs/images/example-street-board.png" alt="City street at dusk template board: building with lit shopfronts, street lamp, pedestrian, sedan with wheels, plane tree and bench"><br><sub><b>City street at dusk</b> · 28 mm · 16:9 · sedan, pedestrian, street lamp, building, bench, plane tree</sub></td>
</tr>
<tr>
<td valign="top"><img src="docs/images/example-product-board.png" alt="Perfume product shot template board: perfume bottle on a white pedestal against a grey backdrop"><br><sub><b>Perfume product shot</b> · 85 mm · 1:1 · a 7 × 14 × 5 cm bottle sitting on a 0.9 m pedestal</sub></td>
<td valign="top"><img src="docs/images/example-office-board.png" alt="Home office portrait template board: seated man at a desk facing a monitor, desk lamp, bookshelf, window wall"><br><sub><b>Home office portrait</b> · 50 mm · 16:9 · seated person facing the monitor, desk lamp, bookshelf</sub></td>
</tr>
</table>

### 2. Reference pack: board, depth, semantic

**Export → Reference pack** renders all three from the shot camera at 1600 px, pixel aligned. The shapes give the depth and semantic maps real silhouettes (a person, a car with wheels) instead of boxes.

<table>
<tr>
<td width="33%" valign="top"><img src="docs/images/example-street-board.png" alt="Street reference board"><br><sub><b>Reference board</b>: render, numbered labels, camera slate, object legend with sizes and XYZ</sub></td>
<td width="33%" valign="top"><img src="docs/images/example-street-depth.png" alt="Street depth map, white near and black far"><br><sub><b>Depth map</b>: white near, black far; range 5.88 to 18.76 m, stored in the Image JSON</sub></td>
<td width="33%" valign="top"><img src="docs/images/example-street-semantic.png" alt="Street semantic map with one flat colour per object"><br><sub><b>Semantic IDs</b>: one flat colour per object, grey floor, black background</sub></td>
</tr>
</table>

<details>
<summary>Depth and semantic maps for the other templates</summary>

| Template | Depth | Semantic |
|---|---|---|
| Christmas | <img src="docs/images/example-xmas-depth.png" width="360" alt="Christmas depth map"> | <img src="docs/images/example-xmas-semantic.png" width="360" alt="Christmas semantic map"> |
| Product | <img src="docs/images/example-product-depth.png" width="360" alt="Product depth map"> | <img src="docs/images/example-product-semantic.png" width="360" alt="Product semantic map"> |
| Office | <img src="docs/images/example-office-depth.png" width="360" alt="Office depth map"> | <img src="docs/images/example-office-semantic.png" width="360" alt="Office semantic map"> |

</details>

### 3. Generated prompt and Image JSON

The **Prompt** tab writes this live from the street scene above. Positions come from the visible part of each object, facing from its front arrow, gaps from the real distance between footprints. Full text: [`docs/examples/street-prompt.txt`](docs/examples/street-prompt.txt).

```text
Create an image. Photorealistic street photography, moody blue hour with warm practical lights, 28 mm.
Scene: A rain-soaked city street at dusk, reflections on wet asphalt, light drizzle.

Follow the attached spatial reference exactly. Replace every numbered proxy box with the object described,
keeping the camera, framing, relative depth and real-world proportions. Do not render the boxes, numbers, labels or grid.

Camera: 28 mm lens, 16:9 frame, eye height 1.6 m, tilted 2° down, 11.02 m from the point of interest,
65° horizontal field of view.

Objects, nearest first:
2. Pedestrian: Woman in a long beige coat walking, holding a black umbrella. left of frame, foreground,
   facing the camera, 7.82 m from camera. Size 0.5 × 1.7 × 0.35 m, turned 20°.
5. Bench: Wooden park bench with iron legs. left of frame, foreground, in profile, facing screen-right,
   8.1 m from camera. Size 1.8 × 0.85 × 0.6 m, turned 90°.
3. Street lamp: Cast-iron street lamp, warm sodium light. left of frame, foreground, 9.75 m from camera.
1. Sedan: Dark blue sedan, wet glossy paint, headlights on. centre of frame, foreground, in profile,
   facing screen-right, 10.06 m from camera. Size 1.82 × 1.48 × 4.65 m, turned 90° (measured).
6. Plane tree: Bare plane tree, wet branches. right of frame, midground, 13.49 m from camera.
4. Building facade: Brick apartment building, lit shop windows on the ground floor. upper centre of frame,
   background, facing the camera, 16.33 m from camera. Size 16 × 9 × 0.6 m.

Spatial relationships:
Pedestrian is to the right of Bench, 1.21 m gap between them.
Sedan is to the right of Pedestrian, 1.34 m gap between them.
Plane tree is behind Sedan, 0.89 m gap between them.

Avoid: text, labels, watermarks, boxes, grid lines, extra people, distorted proportions.
```

**Export → Image JSON** gives the same shot as data for a pipeline or a model that reads structured input. Full file: [`docs/examples/street-image.json`](docs/examples/street-image.json).

<details>
<summary><b>Image JSON excerpt</b></summary>

```json
{
  "kind": "xync.image-reference",
  "image": { "width": 1600, "height": 900, "aspect": "16:9" },
  "camera": {
    "lensMm": 28, "fovDeg": { "horizontal": 65.47, "vertical": 39.76 },
    "intrinsics": { "fx": 1244.44, "fy": 1244.44, "cx": 800, "cy": 450 }
  },
  "depthMap": { "nearM": 5.88, "farM": 18.76, "gamma": 1.15,
                "decode": "depthM = near + (far - near) * (1 - (v / 255) ^ (1 / 1.15))" },
  "objects": [
    { "index": 1, "name": "Sedan", "shape": "car",
      "facing": { "label": "in profile, facing screen-right", "angleDeg": 87 },
      "image": { "bbox": [635, 418, 1278, 626], "centre": [944, 512], "coveragePct": 9.28,
                 "region": "centre", "depthBand": "foreground" } },
    { "index": 2, "name": "Pedestrian", "shape": "person",
      "facing": { "label": "facing the camera", "angleDeg": 17 },
      "world": { "base": [-1.6, 0, -4.5], "sizeM": { "width": 0.5, "height": 1.7, "depth": 0.35 },
                 "yawDeg": 20, "footprintM2": 0.18, "volumeM3": 0.3 },
      "camera": { "depthM": 7.61, "distanceM": 7.82 } }
  ]
}
```

</details>

### 4. From layout to generated image

![Step 1](https://img.shields.io/badge/1-layout%20in%20xync-8b5cf6?style=flat-square&labelColor=1b1c21)
![Step 2](https://img.shields.io/badge/→-reference%20board%20%2B%20depth%20%2B%20prompt-8d909a?style=flat-square&labelColor=1b1c21)
![Step 3](https://img.shields.io/badge/2-generated%20image-3ecf8e?style=flat-square&labelColor=1b1c21)

<table>
<tr>
<td width="38%" valign="top"><img src="docs/images/layout-wide.png" alt="xync shot camera layout: Santa Claus left, Christmas tree and fireplace behind, presents centre, armchair and person right"><br><sub><b>Layout</b>: 6 proxies framed by CAM 01, 35 mm, 16:9. Santa (2) on the left, tree (1) and fireplace (3) behind, presents (4) in the centre, armchair (5) and a person (6) on the right</sub></td>
<td width="62%" valign="top"><img src="docs/images/result-santa-guest.webp" alt="Generated image: Santa with a sack by the stone fireplace, decorated tree, presents in the centre, green armchair and a woman in a cream sweater on the right"><br><sub><b>Result</b>: each proxy replaced by its description. Santa stays left by the fireplace, the tree behind, gifts centre-floor, the green velvet armchair right, and the person becomes the foreground figure on the right</sub></td>
</tr>
<tr>
<td valign="top"><img src="docs/images/layout-closeup.png" alt="Closer xync layout with Santa large in the left foreground"><br><sub><b>Variant layout</b>: Santa moved into the left foreground, presents centre, armchair right</sub></td>
<td valign="top"><img src="docs/images/result-santa-armchair.png" alt="Generated image: Santa seated in the left foreground, fireplace and tree behind, green armchair right"><br><sub><b>Variant result</b>: Santa dominant on the left, fireplace and tree behind him, armchair kept on the right</sub></td>
</tr>
<tr>
<td valign="top"><img src="docs/images/layout-street.png" alt="xync City street at dusk layout with the Prompt tab showing the generated prompt"><br><sub><b>Street layout</b>: <i>City street at dusk</i>, 28 mm, 16:9, eye height 1.35 m. Bench (5) bottom left, pedestrian (2) centre, sedan (1) centre right, street lamp (3) left, facade (4) behind, plane tree (6) right; the Prompt tab writes the prompt live</sub></td>
<td valign="top"><img src="docs/images/result-street.webp" alt="Generated image: rainy city street at dusk, woman in a beige coat with an umbrella walking past a wet bench and a lit street lamp, dark sedan with headlights on, brick shopfronts behind, bare plane tree on the right"><br><sub><b>Street result</b>: the bench in the left foreground, the woman with a black umbrella in the centre, the lamp post beside her, the dark sedan with headlights on to the right, brick shopfronts behind and the bare plane tree on the right</sub></td>
</tr>
</table>

> The proxies fix **where** things go and **how big** they are; the descriptions and style fields decide **what** they look like. These three layouts were made with an earlier build that drew plain boxes. The results were generated with external image models, which are not part of xync studio.

### 5. From timeline to generated video

![Step 1](https://img.shields.io/badge/1-keys%20on%20the%20timeline-8b5cf6?style=flat-square&labelColor=1b1c21)
![Step 2](https://img.shields.io/badge/2-Video%20JSON%20%2B%20board-8d909a?style=flat-square&labelColor=1b1c21)
![Step 3](https://img.shields.io/badge/3-Gemini%20video-4285F4?style=flat-square&logo=googlegemini&logoColor=white&labelColor=1b1c21)
![Clip](https://img.shields.io/badge/clip-10%20s%20%C2%B7%201280%C3%97720%20%C2%B7%2024%20fps-3ecf8e?style=flat-square&labelColor=1b1c21)

<table>
<tr>
<td width="50%" valign="top"><img src="docs/images/video-timeline.webp" alt="xync Video workspace: shot camera at 45 mm 1:1, Santa proxy selected with gizmo, timeline with camera and object keys"><br><sub><b>1 · Block the motion.</b> In the <b>Video</b> workspace, pose the camera and objects and press <b>Set key</b> at each time. Diamonds mark keys for the camera and every object; scrub to preview the smooth in-between.</sub></td>
<td width="50%" valign="top"><img src="docs/images/gemini-christmas.gif" alt="Gemini-generated video: camera pushes in on Santa by the fireplace while he turns and gestures toward the fire"><br><sub><b>3 · Generated clip.</b> Google Gemini, given the reference and the motion JSON: the camera pushes in on Santa by the fireplace while he turns toward the fire. <a href="docs/video/gemini-christmas.mp4">Full MP4 (10 s, 6 MB)</a></sub></td>
</tr>
<tr>
<td colspan="2"><img src="docs/images/gemini-christmas-strip.jpg" alt="Three frames from the Gemini clip at 0 s, 5 s and 9.6 s: wide shot, Santa gesturing at the fireplace, close-up"><br><sub>Frames at 0 s · 5 s · 9.6 s: wide establishing shot, Santa turns to the fire, close-up. The room layout, tree, fireplace and window stay where the proxies put them.</sub></td>
</tr>
</table>

**2 · Export the motion.** Press **Video JSON** on the timeline (or **Export → Video JSON**). xync turns the keys into camera moves and object motion a video model can follow, plus a timed video prompt:

```text
Create a 10 second video, 16:9, 24 fps. Photorealistic, cinematic, warm practical lighting, soft shadows, 35 mm film look.
Scene: A cosy living room on Christmas Eve, a stone fireplace burning, snow falling outside the window.

The first frame matches the attached reference board for key 1. Replace every numbered proxy box with
the object described and keep sizes, positions and the room layout consistent for the whole clip.

Timing:
0.00–4.00 s: Camera: dolly in 2.21 m, truck right 0.06 m, lower 0.25 m, pan left 1°.
             Santa Claus moves 0.36 m screen-left and toward the camera, turns 35° toward screen-left.
4.00–8.00 s: Camera: dolly in 1.8 m, truck right 0.14 m, lower 0.15 m, pan right 3°, tilt up 2°.
             Santa Claus turns 20° toward screen-right.
8.00–10.00 s: Hold the final frame.

Motion is smooth with gentle ease-in and ease-out. No cuts.
```

<details>
<summary><b>Video JSON excerpt</b> · full file: <a href="docs/examples/christmas-video.json">docs/examples/christmas-video.json</a></summary>

```json
{
  "kind": "xync.video-reference",
  "video": { "durationS": 10, "fps": 24, "frames": 240, "aspect": "16:9", "resolution": [1280, 720], "cuts": 0 },
  "keyframes": [
    { "key": 1, "t": 0, "frame": 0,
      "camera": { "position": [0.4, 2.1, 4.6], "aimPoint": [-0.6, 1.1, -4], "lensMm": 35, "eyeHeightM": 2.1, "distanceToAimM": 8.72 } },
    { "key": 2, "t": 4, "frame": 96,
      "camera": { "position": [0.2, 1.85, 2.4], "aimPoint": [-0.6, 1.2, -3.5], "distanceToAimM": 5.99 } },
    { "key": 3, "t": 8, "frame": 192,
      "camera": { "position": [0.1, 1.7, 0.6], "aimPoint": [-0.2, 1.45, -3], "distanceToAimM": 3.62 } }
  ],
  "segments": [
    { "from": 0, "to": 4, "easing": "smoothstep",
      "camera": { "dollyM": 2.21, "truckM": 0.06, "pedestalM": -0.25, "panDeg": -1, "tiltDeg": 0 },
      "objects": [ { "name": "Santa Claus", "rightM": -0.32, "towardCameraM": 0.16, "turnDeg": -35 } ] },
    { "from": 4, "to": 8,
      "camera": { "dollyM": 1.8, "truckM": 0.14, "pedestalM": -0.15, "panDeg": 3, "tiltDeg": 2 },
      "objects": [ { "name": "Santa Claus", "turnDeg": 20 } ] },
    { "from": 8, "to": 10, "camera": { "description": "hold on key 3" } }
  ]
}
```

</details>

> The clip was generated with Google Gemini from an xync timeline; the screenshot shows that timeline. The JSON example above was exported from the built-in Christmas template with a matching push-in. Video models treat the numbers as strong guidance, not exact constraints.

### 6. Workspaces

<table>
<tr>
<td width="50%"><img src="docs/images/scene-3d.png" alt="Scene 3D workspace with free orbit camera"><br><sub><b>Scene 3D</b>: free orbit around the scene, with the shot camera's view cone shown</sub></td>
<td width="50%"><img src="docs/images/storyboard.png" alt="Storyboard export with two keyframes"><br><sub><b>Storyboard</b>: one reference board per keyframe, with object legend</sub></td>
</tr>
</table>

---

## Quick start

The app is one file, `index.html`. It loads Three.js from the jsDelivr CDN, so it needs an internet connection and must be served over HTTP (opening the file directly will not load the 3D engine).

```bash
git clone https://github.com/dexterR35/xync-studio.git
cd xync-studio
python -m http.server 5178
```

Then open **http://localhost:5178**. Any static file server works.

### Project layout

```text
xync-studio/
├── index.html                  the whole app: UI, 3D viewport, exports
├── README.md
└── docs/
    ├── REFERENCE.md            schemas, maths, audit rules, templates, API plan
    ├── examples/
    │   ├── street-prompt.txt   generated text prompt
    │   ├── street-image.json   Image JSON export
    │   └── christmas-video.json Video JSON export
    ├── images/                 templates, reference packs, layouts and results
    └── video/
        └── gemini-christmas.mp4
```

---

## Features

### Workspaces

| | Workspace | What you do there | Status |
|:-:|---|---|:-:|
| ![](https://img.shields.io/badge/01-Image-8b5cf6?style=flat-square) | **Image** | Compose one camera shot and export its reference maps | ![](https://img.shields.io/badge/working-3ecf8e?style=flat-square) |
| ![](https://img.shields.io/badge/02-Video-f2b54a?style=flat-square) | **Video** | Key the camera and every object on a timeline, play it back, export a storyboard and Video JSON | ![](https://img.shields.io/badge/working-3ecf8e?style=flat-square) |
| ![](https://img.shields.io/badge/03-Scene%203D-3ecf8e?style=flat-square) | **Scene 3D** | Orbit freely, inspect from any angle, move the shot camera to the view | ![](https://img.shields.io/badge/working-3ecf8e?style=flat-square) |

### Editor

| Area | Features |
|---|---|
| **Low-poly shapes** | 20 shapes: person, seated person, car, tree, Christmas tree, chair, sofa / armchair, table / desk, bench, lamp / street lamp, door, wall, building, shelf, screen, bottle / vase, plinth, fireplace, gift stack, box. Each fills its exact W × H × D box, and the box outline stays visible for measuring. People keep human proportions and car wheels stay round at any size. Shapes are guessed from the name and description and can be changed in the inspector |
| **Front and facing** | Every shape has a front (face and nose, headlights, screen, seat), marked by a purple arrow on the floor. The inspector, prompt and JSON say how each object faces the shot camera: *facing the camera*, *three-quarter view*, *in profile, facing screen-right*, *turned away* or *facing away from the camera* |
| **Viewport** | Three.js renderer with soft shadows · move, rotate (yaw) and resize gizmos · snapping to 0.1 m, 15° and 0.05 m · click to select · labels with live W × H × D that move apart when they overlap |
| **Grid** | Floor grid at 25 cm, 50 cm or 1 m · floor size 10, 20, 30 or 60 m · X and Z axes · show or hide |
| **Dimensions** | Purple dimension lines on the selected object for width, height and depth, with metre readouts in the viewport · imperial equivalents (ft and in) in the inspector |
| **Shot camera** | Focal length 14 to 135 mm (36 mm on the long side) · lens presets 14, 24, 35, 50, 85, 135 · aspect 16:9, 4:3, 1:1, 9:16, 21:9 · editable position and aim point in metres · live field of view, eye height, tilt, heading and distance · Shot / Free view toggle |
| **Frame guides** | Rule of thirds, golden ratio, centre cross or diagonals over the shot, plus title-safe and action-safe boxes |
| **Layers** | **Composition** (lit, labelled) · **Depth** (grayscale, white near, auto near/far range) · **Semantic** (flat object colours, no lighting) |
| **Scene list** | Search · show/hide · lock · measurement status dot |
| **Proxy library** | Person, Car, Tree, Chair, Table, Sofa, Bench, Lamp, Door, Screen, Wall, Box, each at a typical real-world size |
| **Templates** | Christmas Eve living room · City street at dusk · Perfume product shot · Home office portrait |
| **Inspector** | Name, colour, shape, AI description · X Y Z position · W H D size · yaw · drag a field's label to scrub its value |
| **Measurements** | Per object: distance to camera, share of the image it covers, top height, footprint m², volume m³, nearest gap to another object, facing |
| **Measurement status** | ![](https://img.shields.io/badge/●-User--verified-3ecf8e?style=flat-square&labelColor=1b1c21) ![](https://img.shields.io/badge/●-Geometry--derived-8b5cf6?style=flat-square&labelColor=1b1c21) ![](https://img.shields.io/badge/●-Model--predicted-f2b54a?style=flat-square&labelColor=1b1c21) ![](https://img.shields.io/badge/●-Unknown-5e616b?style=flat-square&labelColor=1b1c21) |
| **Floor lock** | Keeps every object on or above the floor (Y ≥ 0); turn it off for pits or below-ground objects |
| **Audit** | Live checks: intersecting objects, objects below the floor or floating, camera inside an object, objects outside the frame, cut by the edge or too small to read, missing descriptions, duplicate names, unmeasured sizes. Click an item to select the object |
| **Reference image** | Drop a photo to trace over, shown inside the shot frame with adjustable opacity |
| **Prompt** | Written live from the shot camera: frame position, depth band, facing, distance, size, yaw, field of view, what sits on top of what, and the real gap between neighbours. Scene, style and avoid fields; optional XYZ coordinates |
| **Timeline** | Set and delete keys · smooth interpolation of objects and camera · scrub · play · duration up to 600 s |
| **Project** | Undo / redo (120 steps) · autosave in the browser · save and open `.xync.json` projects |

### Exports

| Export | Format | Contents |
|---|:-:|---|
| Reference board | PNG | Shot render, numbered labels, front arrows, camera slate, object legend with sizes and XYZ |
| Depth map | PNG | Grayscale depth from the shot camera, white near, black far, with real silhouettes |
| Semantic IDs | PNG | One flat colour per object, grey floor, black background |
| Reference pack | 3 × PNG | All three above from the same camera, pixel aligned |
| Storyboard | PNG per key | A reference board at every keyframe |
| Prompt | Clipboard | Image prompt built from the scene ([example](docs/examples/street-prompt.txt)) |
| Scene JSON | Clipboard / `.xync.json` | The editable project: objects, camera, prompt fields, view settings and timeline |
| **Image JSON** | Clipboard / `.json` | Image size, camera intrinsics and view matrix, field of view, depth-map range and decode formula, and per object its shape, facing, 2D pixel box, coverage, region, depth, size, footprint, volume, relations and audit notes ([example](docs/examples/street-image.json) · [schema](docs/REFERENCE.md#image-json)) |
| **Video JSON** | Clipboard / `.json` | Length, fps, resolution, every key's camera and object transforms, per-segment camera moves (dolly, truck, pedestal, pan, tilt) and object motion, and a timed video prompt ([example](docs/examples/christmas-video.json) · [schema](docs/REFERENCE.md#video-json)) |

---

## AI models

The browser app runs **without** any AI model: everything above is manual and works today. The models below belong to the planned **local engine** (a FastAPI service on the GPU) that will analyse photos and build scenes automatically.

![SAM required](https://img.shields.io/badge/SAM%203.1-required-f25c5f?style=flat-square&labelColor=1b1c21)
![Depth candidates](https://img.shields.io/badge/metric%20depth-test%20candidates-f2b54a?style=flat-square&labelColor=1b1c21)
![Engine](https://img.shields.io/badge/local%20engine-planned-8d909a?style=flat-square&labelColor=1b1c21)

| Stage | Model | Role | Output | Priority |
|---|---|---|---|:-:|
| Tagging | **RAM++** (Recognize Anything Plus) | Name what is in the photo | Tags and scores | ![](https://img.shields.io/badge/core-8b5cf6?style=flat-square) |
| Segmentation | **SAM 3.1** | Cut out every object from text prompts and tags; video tracking where supported | Instance masks, boxes, stable IDs | ![](https://img.shields.io/badge/required-f25c5f?style=flat-square) |
| Relative depth | **Depth Anything (Small)** | Fast depth preview | Relative depth map, valid mask | ![](https://img.shields.io/badge/core-8b5cf6?style=flat-square) |
| Metric geometry | **MoGe-2** | Real-scale 3D points and camera intrinsics | XYZ map, metric depth | ![](https://img.shields.io/badge/primary%20test-f2b54a?style=flat-square) |
| Metric geometry | **Depth Pro 2** | Alternative metric depth | Metric depth, focal estimate | ![](https://img.shields.io/badge/primary%20test-f2b54a?style=flat-square) |
| Metric geometry | **UniDepth V2** | Alternative metric depth | Metric depth, camera | ![](https://img.shields.io/badge/primary%20test-f2b54a?style=flat-square) |
| Text | **PaddleOCR** | Read signs and labels in the photo | Text polygons | ![](https://img.shields.io/badge/core-8b5cf6?style=flat-square) |
| Pose | **DWPose** | Body pose of people | Joint coordinates | ![](https://img.shields.io/badge/core-8b5cf6?style=flat-square) |
| Vision language | **Quantized VLM** (to be chosen) | Describe objects and the scene | Text descriptions | ![](https://img.shields.io/badge/optional-8d909a?style=flat-square) |
| Reconstruction | **SAM 3D Objects** | Turn a cut-out object into a 3D asset for Scene 3D | Object mesh | ![](https://img.shields.io/badge/optional-8d909a?style=flat-square) |

**Rules for the engine**

- SAM 3.1 is the only segmentation backend. If it fails, the app reports the error and stays in manual mode; it never falls back to an older SAM silently.
- SAM 3D Objects is for reconstruction only, never a segmentation fallback.
- AI predictions are never marked as verified. Original values and manual overrides are stored separately.
- Every model is checked for checkpoint availability, licence, CUDA compatibility, quality and peak VRAM before release. Download each one from its official source ([sources](docs/REFERENCE.md#model-sources)) and read its licence first.

### Non-AI geometry (CPU)

| Library | Used for |
|---|---|
| **OpenCV** | Camera calibration, distortion correction, vanishing points, ground-plane homography |
| **NumPy / SciPy** | Projection maths, robust fitting, optimisation |
| **Open3D** | Point-cloud filtering, oriented bounding boxes |

---

## Hardware targets

| Component | Minimum target | Recommended | Development machine |
|---|---|---|---|
| GPU | RTX 5060 Ti 16 GB | RTX 5060 Ti 16 GB | ![](https://img.shields.io/badge/RTX%205060%20Ti-16%20GB-76B900?style=flat-square&logo=nvidia&logoColor=white) |
| System RAM | 16 GB | 32 GB | ![](https://img.shields.io/badge/64%20GB-3ecf8e?style=flat-square) |
| Storage | 30 GB free SSD | 100 GB NVMe | to be benchmarked |
| CPU | 4 cores / 8 threads | 6 to 8 cores | to be benchmarked |
| OS | Windows 10/11 | Windows 11 | ![](https://img.shields.io/badge/Windows-0078D6?style=flat-square&logo=windows&logoColor=white) |

| Module | Runs on |
|---|---|
| OpenCV geometry, NumPy / SciPy maths, camera calibration | CPU |
| Point-cloud analysis | CPU or GPU |
| Depth Anything Small | GPU, fits comfortably |
| MoGe-2, Depth Pro 2, UniDepth V2 | GPU, test against the 16 GB budget |
| SAM 3.1 | GPU, test the larger variants |
| Spatial viewport | GPU (WebGL), any modern browser |

Models run one at a time with peak VRAM monitored. Extra system RAM holds point maps, high-resolution images, masks and intermediate results. These are targets, not certified specs, until benchmarked.

---

## Tech stack

| Layer | Now (browser prototype) | Planned (desktop) |
|---|---|---|
| Shell | Single HTML page | ![](https://img.shields.io/badge/Tauri-24C8DB?style=flat-square&logo=tauri&logoColor=white) |
| UI | Vanilla JS, Geist font | ![](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black) ![](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) ![](https://img.shields.io/badge/Zustand-443E38?style=flat-square) |
| 3D | ![](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white) | Three.js / React Three Fiber |
| Storage | localStorage, `.xync.json` | ![](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) |
| Engine | none | ![](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![](https://img.shields.io/badge/ONNX%20Runtime-005CED?style=flat-square&logo=onnx&logoColor=white) ![](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white) ![](https://img.shields.io/badge/NVML-76B900?style=flat-square&logo=nvidia&logoColor=white) |
| Schema | Plain JSON | Zod + Pydantic, versioned migrations |

---

## Roadmap

| # | Milestone | Acceptance test | Status |
|:-:|---|---|:-:|
| 1 | Foundation: schema, assets, undo, persistence | Save and reopen an identical scene; offline launch | ![](https://img.shields.io/badge/partial-f2b54a?style=flat-square) |
| 2 | Metric viewport: picking, gizmos, dimensions, camera, grid | A synthetic 1 m cube projects correctly | ![](https://img.shields.io/badge/done%20in%20browser-3ecf8e?style=flat-square) |
| 3 | Image exports: IDs, depth, masks, board, manifest | Pixel-aligned passes, reproducible PNG / JSON | ![](https://img.shields.io/badge/partial-f2b54a?style=flat-square) |
| 4 | AI and geometry: SAM 3.1, RAM++, depth, OCR, pose, calibration | Benchmarked on the RTX 5060 Ti against tape-measured scenes | ![](https://img.shields.io/badge/planned-8d909a?style=flat-square) |
| 5 | Video: timeline, interpolation, camera paths, storyboard | Keys reproduce exact transforms at their times | ![](https://img.shields.io/badge/done%20in%20browser-3ecf8e?style=flat-square) |
| 6 | Scene 3D: imports, reconstruction, GLB export | Round-trip GLB keeps transforms and IDs | ![](https://img.shields.io/badge/partial-f2b54a?style=flat-square) |
| 7 | Release: installer, model manager, licences, recovery | Offline, 16/32/64 GB profiles, OOM recovery | ![](https://img.shields.io/badge/planned-8d909a?style=flat-square) |

---

## Keyboard shortcuts

| Keys | Action | Keys | Action |
|:-:|---|:-:|---|
| <kbd>W</kbd> | Move | <kbd>F</kbd> | Aim camera at selection |
| <kbd>E</kbd> | Rotate yaw | <kbd>Ctrl</kbd>+<kbd>D</kbd> | Duplicate |
| <kbd>R</kbd> | Resize | <kbd>Del</kbd> | Delete |
| <kbd>C</kbd> | Shot / free camera | <kbd>Ctrl</kbd>+<kbd>Z</kbd> | Undo (<kbd>Shift</kbd> to redo) |
| <kbd>K</kbd> | Set key (Video) | <kbd>Space</kbd> | Play / pause (Video) |

Full schemas, prompt format, coordinate system, shapes, audit rules and the planned API: **[docs/REFERENCE.md](docs/REFERENCE.md)**.

---

## Known limits

- No AI analysis runs in the browser; the top bar says *Manual mode · local engine offline*.
- Reference images are not saved inside project files.
- Yaw only: objects rotate around the vertical axis.
- Shapes are proxies for layout, not final models; poses are standing or seated only.
- External image and video models are not guaranteed to follow coordinates or support every map.

<div align="center">
<sub>xync studio · built for spatially exact AI generation</sub>
</div>
