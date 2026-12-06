# Journey to Mars: A 3D Cinematic Simulation
**Project Report Brief & Reference Document**

---

## 1. Project Title Options
- **Primary Title:** Journey to Mars: A 3D Cinematic Simulation
- **Alternative 1:** Journey to Mars: A Real-Time 3D Space Simulation
- **Alternative 2:** Journey to Mars: A 3D Cinematic Flyby
- **In-App Display Title:** `MARS APPROACH // 01` (HTML Title: *Interstellar Mars Cinematic Preview - 60 FPS Realtime*)

---

## 2. One-Page Abstract
**Journey to Mars: A 3D Cinematic Simulation** is a real-time, web-based 3D space visualization built with HTML, CSS, JavaScript, and Three.js. The project recreates the experience of approaching the planet Mars at 60 frames per second, combining smooth camera movement with a clean, movie-like presentation.

At the center of the scene is a high-detail 3D model of Mars wrapped in a surface texture (`mars_surface.jpg`) and lit with realistic shading. The planet slowly rotates in space, showing key surface regions as the camera moves through an 8-second scripted sequence. To give the experience a cinematic feel, the interface includes widescreen letterbox bars and a minimal heads-up display (HUD) showing the current act and sequence status.

Beyond passive viewing, the simulation offers simple, interactive controls. Users can play or pause the sequence, restart it at any time, scrub through the 8-second timeline using a slider, or switch to **Free Cam** mode to explore the 3D scene from any angle.

Overall, the project demonstrates how modern web graphics can deliver smooth, interactive 3D space experiences directly in a browser without requiring heavy installations or specialized hardware.

---

## 3. Introduction & Background
Space visualization has traditionally required heavy desktop software, specialized GPUs, or pre-rendered video files. With modern WebGL and JavaScript libraries like Three.js, it is now possible to render high-detail 3D planetary environments directly inside a standard web browser at 60 frames per second.

**Journey to Mars: A 3D Cinematic Simulation** bridges the gap between a passive space documentary clip and an interactive 3D application. It presents an 8-second scripted approach toward Mars—inspired by cinematic space films—while still allowing the user to pause, scrub the timeline, or take manual control of the camera at any moment.

---

## 4. Objectives
1. **Real-Time 3D Rendering:** Render a photorealistic 3D Mars and Sun scene in the browser at 60 FPS using Three.js (`r128`).
2. **Cinematic Camera Choreography:** Design a smooth, multi-act camera path that moves from a wide cosmic establishing shot to a close-up planetary approach.
3. **Clean Modular Architecture:** Separate scene setup, planet creation, and sun/lighting logic into clean ES6 modules (`main.js`, `mars.js`, `sun.js`).
4. **Interactive Playback & Exploration:** Provide intuitive user controls (Play/Pause, Restart, Timeline Scrubber, and Free Cam orbit mode) without cluttering the screen.
5. **Movie-Like Presentation:** Use widescreen letterbox bars, ACES Filmic tone mapping, and a minimal HUD to create a cinematic look and feel.

---

## 5. Technology Stack
- **Markup & Styling:** HTML5 (`index.html`), CSS3 (`style.css`)
- **Programming Language:** JavaScript (ES6 Modules)
- **3D Graphics Engine:** Three.js (`r128` via CDN)
- **Rendering API:** WebGL (`THREE.WebGLRenderer` with antialiasing and high-performance power preference)
- **Assets:** `mars_surface.jpg` (planetary surface texture), `sun_flare.png` (solar flare visual)

---

## 6. System Architecture & File Structure
The web preview uses a modular component architecture:

- **`index.html`**
  - Loads Three.js `r128` and `style.css`.
  - Defines the widescreen cinematic letterbox bars (`.top-bar`, `.bottom-bar`).
  - Contains the HUD (`#hud`) with the badge (`Interstellar Sequence • 60 FPS`), title (`MARS APPROACH // 01`), and dynamic act label (`#act-label`).
  - Contains the `#canvas-container` for the WebGL canvas and `#controls-dock` for user interaction.
  - Loads `main.js` as an ES6 module.

- **`main.js`**
  - Initializes `THREE.Scene` with a pitch-black space background (`0x000000`).
  - Configures `THREE.PerspectiveCamera` (40° FOV, world UP `+Y`).
  - Configures `THREE.WebGLRenderer` with `ACESFilmicToneMapping` (exposure `1.35`) and capped device pixel ratio (`Math.min(window.devicePixelRatio, 2)`).
  - Adds ambient space fill light (`0x40322d`, intensity `1.2`).
  - Instantiates Mars at the world origin `(0, 0, 0)` and the Sun at `(-24.0, 14.0, 48.0)`.
  - Manages the 8-second keyframe animation loop, smoothstep interpolation, UI event listeners, and Free Cam mouse-drag orbit controls.

- **`mars.js`**
  - Exports `createMars(THREE, radius = 10.0)`.
  - Builds a high-resolution sphere (`SphereGeometry(10.0, 128, 128)`).
  - Loads `mars_surface.jpg` with mipmapping and `LinearMipmapLinearFilter`.
  - Applies `MeshStandardMaterial` (`roughness: 0.70`, `metalness: 0.02`) for realistic, non-metallic planetary shading.
  - Sets initial rotation (`rotation.y = 2.1`) to face sunlit Tharsis and Olympus Mons toward the camera.
  - Rotates Mars continuously (`rotation.y += 0.0006` per frame).

- **`sun.js`**
  - Exports `createSun(THREE, sunPos)` to provide directional/solar lighting aimed at Mars and solar flare visuals.

- **`style.css`**
  - Styles the full-viewport canvas, cinematic letterbox bars, translucent HUD, and bottom control dock.

---

## 7. Camera Choreography (The 8-Second Sequence)
The simulation uses 4 keyframes over an 8.0-second timeline, interpolated with a smoothstep easing function (`u * u * (3.0 - 2.0 * u)`):

1. **0.0s — `ACT I: COSMIC ESTABLISHING SHOT`**
   - Camera Position: `(-12.0, 3.0, 62.0)` | LookAt: `(5.0, 1.0, 0.0)` | Flare Opacity: `1.0`
   - Wide shot with Mars framed on the right and the Sun visible in the left void.

2. **3.0s — `ACT I: IMMENSE SCALE HOLD`**
   - Camera Position: `(-10.5, 2.8, 58.0)` | LookAt: `(4.8, 1.0, 0.0)` | Flare Opacity: `1.0`
   - Slow cosmic drift emphasizing scale and depth.

3. **5.4s — `ACT II: CINEMATIC RIGHT TURN`**
   - Camera Position: `(-4.0, 1.8, 44.0)` | LookAt: `(3.0, 0.5, 0.0)` | Flare Opacity: `0.35`
   - Camera accelerates forward and rotates toward Mars as the Sun slides out of the left frame.

4. **8.0s — `ACT III: STATELY MARS APPROACH`**
   - Camera Position: `(2.5, 0.5, 26.0)` | LookAt: `(-0.5, 0.0, 0.0)` | Flare Opacity: `0.0`
   - Close approach where Mars dominates the viewport.

---

## 8. Interactive User Controls
- **Play / Pause (`#play-btn`):** Toggles sequence playback between running and paused states.
- **Restart (`#restart-btn`):** Resets `currentTime` and the timeline slider back to `0.0s`.
- **Timeline Scrubber (`#timeline`):** Range slider (`0` to `8` seconds, step `0.01`) allowing instant seeking to any moment in the sequence, with a live time readout (`#time-display`).
- **Free Cam (`#cam-mode-btn`):** Switches between the scripted **CINEMATIC CAM** and interactive **FREE CAM** mode, where users can click and drag to orbit around Mars.

---

## 9. Related Workspace Context (C++ / OpenGL Pipeline)
*(Optional background if the report mentions the broader project)*
The `Martian` workspace also includes a native C++/OpenGL (`main.cpp`, `Planet.cpp`, `Spacecraft.cpp`, `Starfield.cpp`, `PostProcess.cpp`, `AudioEngine.cpp`, `VideoExporter.cpp`) and Python/Blender asset pipeline for offline 1080p/4K 60 FPS video rendering, while the Three.js web app (`index.html`, `main.js`, `mars.js`, `sun.js`, `style.css`) provides the instant, interactive 60 FPS browser preview.

---

## 10. Future Enhancements
- Add atmospheric rim-glow / cloud layer shaders around Mars.
- Include a 3D starfield background and spacecraft flyby model in the web preview.
- Add mouse-wheel zoom in Free Cam mode and touch support for mobile devices.
- Integrate spatial audio or ambient space sound effects synchronized with the timeline.

---

## 11. Conclusion
**Journey to Mars: A 3D Cinematic Simulation** successfully demonstrates how Three.js and WebGL can be used to build a smooth, 60 FPS cinematic space experience in the browser. By combining keyframe camera choreography, realistic planetary texturing, and simple interactive controls, the project delivers both visual storytelling and hands-on 3D exploration.
