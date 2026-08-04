# Body + Hands + Ball Segmentation Website

A static browser website — no build step, no server-side upload. Camera frames
are processed entirely inside your browser using MediaPipe Tasks Vision
(WebAssembly + WebGL), streamed from Google's CDN.

## What it does

- **Body segmentation** — colors the head, torso, arms, and legs using
  MediaPipe's Pose Landmarker (33-point body model) with a live person mask.
- **Full hand skeletons** — tracks all 21 joints per hand (thumb, index,
  middle, ring, pinky, each with MCP/PIP/DIP/tip) via MediaPipe's Hand
  Landmarker, drawn as filled, color-coded fingers with a palm region.
- **Ball detection & highlighting** — finds the COCO "sports ball" class with
  the Object Detector model, draws a highlighted outline around it (orange =
  detected, green = held), and estimates whether a hand is holding it by
  comparing the ball's position to each hand's palm center (falling back to
  the pose wrist point if no hand is visible).

## Run it locally (Mac)

1. Put this folder anywhere on your Mac, e.g. your Desktop.
2. Open Terminal.
3. Run:

   ```bash
   cd ~/Desktop/body-ball-website
   python3 -m http.server 8000
   ```

4. Open **http://localhost:8000** in Chrome, Safari, or Edge.
5. Click **Start camera** and allow camera access when prompted.

A local server (rather than double-clicking the file) is required because
browsers only grant camera access on `http://localhost` or `https://`
origins, not on `file://` pages.

## Notes

- Everything runs client-side — nothing is uploaded anywhere.
- The first load downloads ~15–20 MB of models from Google's CDN and caches
  them; subsequent loads are faster.
- If your Mac doesn't have Python 3, use `npx serve .` instead (requires
  Node.js), or any other static file server.
- Click **Start recording** to capture the processed (dual-panel) output as a
  downloadable `.webm`/`.mp4` file.
