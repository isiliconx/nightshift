# NIGHT SHIFT — Underground City

A self-contained, code-generated interactive nighttime urban cutaway. The four visible elevations are the street, ticket concourse, Line A and the perpendicular Line B below. The project uses browser-native WebGL 2, not a downloaded 3D engine, texture pack or model library. All 3D geometry and sign textures are synthesized from the source. The look is a detailed, physically inspired miniature rather than a path-traced photorealistic render.

## Run

From this directory, run:

```sh
python3 run.py
```

The standard-library server opens `http://127.0.0.1:8000/` in the default browser. No package installation or network access is needed. Use a WebGL 2-capable browser with hardware acceleration enabled. Alternatively, open the standalone HTML supplied separately, or open `index.html` directly where local scripts are allowed. `python3 run.py --port 8080` selects another port; `--no-browser` prevents automatic browser launch.

## Controls

- Mouse or one-finger drag: unlimited horizontal orbit, limited vertical elevation.
- Wheel or two-finger pinch: zoom (distance 30–94 scene units).
- Release input: the camera eases back into its automatic orbit after three seconds.
- Pause/Play: freeze/resume the simulation and automatic orbit.
- Reset view/Home: return to the initial three-quarter framing.
- Left/right arrows and +/− also control the camera; Space pauses/resumes.

## Simulation and rendering

The world uses a deterministic, 96-second repeating timeline. The traffic signal cycle is 16 seconds; the pedestrian crossing direction alternates between cycles. The main train cycles every 32 seconds and the lower train every 48 seconds. Arrival, dwell, door movement, boarding, disembarkation and departure are computed from their respective timelines. Three staircase/escalator pairs have circulating riders and moving treads. Geometry is instanced; the renderer uses a directional shadow map, local cool and warm lights, train headlight falloff, procedural material noise, glow bloom and filmic tone mapping.

The initial composition faces the exposed station, but a full orbit also reveals the closed rear retaining wall. The trains and pedestrians are simplified procedural figures; no skeletal model files are used. Passenger paths are scripted, rather than a collision-avoidance or physically accurate transit simulation.

## Files

- `index.html` — page and controls
- `scene.js` — geometry, materials, simulation, camera, and rendering
- `run.py` — one-command offline launcher
- `qa_export.js`, `qa_render.py` — optional independent native visual QA (Linux EGL/Mesa, Node, NumPy, Pillow)
- `qa/` — reference renders and verification results

## Verification

The browser available in the build environment blocked local navigation and did not expose WebGL 1 or 2. Browser interaction and target-device frame rate therefore could not be tested there. An independent native OpenGL ES 3.2/EGL llvmpipe renderer compiled and linked the exact four GLSL shader programs, exported the exact JS-generated geometry and timeline state, and rendered seven reference views. The native harness generates sign text using Pillow in place of browser Canvas2D. All seven final frames returned GL error 0; loop-start and loop-end PNGs are byte-identical. The final preview was rendered at 2800 x 1800 and downsampled to 1400 x 900. The visual composition was revised twice after inspecting the earlier renders.

Re-run optional native visual QA with `QA_SCALE=2 python3 qa_render.py` (on Linux with the dependencies above). The browser exposes `window.diorama.seek(seconds, azimuth, elevation, distance)` for deterministic frame capture; `window.diorama.play()` resumes animation. The initial scene starts at 11.5 seconds to show the train dwell and crowd exchange.
