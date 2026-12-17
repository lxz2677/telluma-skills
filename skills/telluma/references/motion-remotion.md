# Motion-Graphic Video Cards (Remotion / Manim)

Use this reference **on demand** when a Telluma board needs dynamic principle animations—such as attention weight arcs, concurrent pipelines, vector clustering, state-machine transitions, or data evolution—embedded natively via `kind: "video"`.

---

## 5 Iron Rules

### Rule 1 — 一卡一幕（Single-Beat）
- Each video card illustrates **one single concept or state transition** (`2–4s`).
- Never pack two narrative beats into one clip: doing so hijacks live pacing and hides the first beat once the clip finishes.
- Split multi-stage explanations into adjacent Telluma `steps` so the presenter keeps rhythm control via `Space`.

### Rule 2 — 绝不套娃（No Nested Telluma Chrome）
- Leave macro text cards, headings, callouts, grouping frames, and step-to-step arrows to **Telluma's native canvas**.
- Use Remotion / Manim **strictly for pure graphic motion** that static cards cannot express (weighted attention curves, token flows, worker pools, cluster projections, state machines, live curves).
- Do not render fake slides, browser chrome, or Telluma-style card boxes inside the video.

### Rule 3 — 严守模板精确 Token（Zero Style Clash）
- Always call `list_templates` first and read the target template's exact `themes.light` or `themes.dark` tokens:
  - `canvas_bg`, `dot_color`, `highlight`, `edge`
  - `card_styles[].{id, bg, border, text, tag, body, focus_ring, radius}`
  - `code_theme.{outer_bg, code_bg, keyword, string, function, property, number}`
- Set the video background to the exact `canvas_bg` hex and embed with `frame: "seamless"` so the animation melts borderlessly into the canvas.
- **Light / Dark theme caveat**: A `frame: "seamless"` clip bakes one fixed `canvas_bg` into its pixels, so toggling Light ↔ Dark on the same board will reveal its rectangular edge against the opposite theme. If the creator expects to switch Light ↔ Dark freely on one board (or in exported HTML), either use `frame: "card"` / `"window"` or render a matching dark variant against `themes.dark.canvas_bg`.
- **No cyber-neon glow, heavy drop shadows, or rubbery jelly bounce.** Use critically damped springs in Remotion:
  ```ts
  spring({ frame, fps, config: { damping: 20, stiffness: 175, mass: 0.85 } }) // stiffness 170–185
  ```

### Rule 4 — 末帧即完整终态（End-Frame Completeness）
- Telluma automatically probes the **95% end-frame** as the edit-mode poster PNG and holds on the final frame when `playback: "hold"`.
- For single-beat evolution clips (`playback: "hold"`), settle cleanly on the **most informative final state** during the last `~0.5s` (never fade out to blank).
- For ambient continuous clips (`playback: "loop"`), keep the core diagram visible across every frame and loop only subtle motion seamlessly.

### Rule 5 — 推荐参数与完整 MCP 交付流
- **Canvas & Render Specs**:
  - Logical size: `720×440` or `800×480` (landscape card proportion matching Telluma's `560px` default card width)
  - Frame rate & Retina export: `60fps`, `--scale=2`, H.264 `.mp4` (`--pixel-format=yuv420p`, target `~150–450 KB` per clip)
  ```bash
  npx remotion render <CompId> out/beat.mp4 \
    --codec=h264 --pixel-format=yuv420p --scale=2 --crf=20
  ```
- **MCP Delivery Flow**:
  1. Call `list_templates` → copy exact `themes.light` (or `themes.dark`) tokens into the Remotion palette.
  2. Render the single-beat `.mp4` clip locally.
  3. Insert via `create_board` or `edit_board` with:
     ```json
     {
       "key": "anim_attention",
       "kind": "video",
       "video_path": "/abs/path/to/beat.mp4",
       "frame": "seamless",
       "playback": "hold",
       "muted": true
     }
     ```
     *(Use `frame: "window"` for screen recordings or `frame: "card"` with optional `markdown` caption when a framed border is desired.)*
  4. Call `render_preview` (`mode: "overview"` and `mode: "step"`) to verify that the 95% end-frame poster blends seamlessly with the canvas background and causes zero overlap.
