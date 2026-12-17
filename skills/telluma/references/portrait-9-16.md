# 9:16 Portrait Short-Video Authoring Guide

Load this reference **only** when the user explicitly asks for a **9:16 portrait / vertical** board (e.g., Douyin / Xiaohongshu / WeChat Channels / YouTube Shorts / Reels) or asks to adapt an existing landscape board into a separate portrait `.telluma` file.

---

## Core Principle: Separate Board, Native Rhythm

Portrait short videos are a **different narrative medium** from 16:9 widescreen walkthroughs—do not mechanically compress a wide horizontal board into a narrow column. Create a dedicated portrait `.telluma` file (e.g. `<topic>-portrait.telluma` or `<topic>-竖屏.telluma`) while keeping any existing landscape board untouched.

---

## 5 Portrait Rules

### 1. Card Width & Aspect Discipline
- Target card widths **`340–420px`** (Telluma's portrait playback camera automatically fills **86%** of the 9:16 frame width on single-card steps and **90%** on multi-card steps, centered slightly above the bottom short-video caption safe area).
- Keep card heights compact (`<= 460px` per step) so every focused step reads effortlessly on a phone screen without zooming out.
- Never place wide `600px+` text or code cards in a portrait board.

### 2. One Beat per Step (No Wide Horizontal Multi-Card Rows)
- **Prefer 1 card per step** for crisp, punchy phone pacing.
- When a step genuinely needs 2 complementary cards (e.g., a `stat`/`stamp` + short takeaway, or a diagram + verdict), stack them **vertically** (`step_layouts[].arrange: "column"`), never side-by-side (`row` / `hero_left` / `hero_right` shrink text on 9:16 screens).
- Limit a step to **at most 2 cards** in portrait mode.

### 3. Punchier Copy & Short Code Lines
- **Text cards**: 1 crisp headline + at most **2–3 short bullets** (each bullet ideally `<= 18` Chinese chars or `<= 45` English chars). Split dense landscape cards across 2–3 quick steps instead of creating tall "noodle" cards.
- **Code cards**: Trim to the essential **4–8 lines** with **<= 36 chars per line** so code never wraps awkwardly on mobile screens.
- **Speaker notes (`step_notes`)**: Write tighter, hook-first spoken beats suited to 30–90 second vertical videos.

### 4. Vertical Spatial Flow & Media Ratios
- Prefer **`flow_vertical`** (for tight 4–8 step vertical feeds) or **`story_map`** with primarily downward/diagonal steps (`below`, `below_right`, `below_left`) so camera flights feel like a natural vertical scroll with subtle spatial depth.
- **Remotion / Manim motion cards (`kind: "video"`)**: Render at **1:1 (`600×600`)** or **4:5 (`600×750`)** (`--scale=2` Retina, 2–4s single-beat) so the animation commands the portrait frame instead of leaving huge empty margins above and below.

### 5. Mandatory 9:16 Visual Self-Check (`render_preview`)
- After `create_board` / `edit_board`, inspect key steps using **`render_preview(mode: "step", aspect: "9:16", step_index: ...)`**!
- Verify:
  1. Headlines and body text feel bold and instantly readable at mobile viewing size;
  2. No tall noodle cards or squished side-by-side rows;
  3. Clean breathing room above the bottom 12% short-video caption zone.
- Remind the user they can press **`⇧⌥⌘R`** (or set **Settings › Playback › Auto-fit window aspect on play › 9:16**) in Telluma Desktop to record at exact 9:16.

---

## Adapting an Existing Landscape Board to Portrait
1. Call `inspect_board(path, include_full_content: true)` on the landscape `.telluma`.
2. Distill and restructure the content following the 5 rules above (split dense cards, replace 3-column comparisons with sequential steps or a compact `bar` card, shorten code lines).
3. Save to a **new** portrait `.telluma` path via `create_board`, self-check key steps with `render_preview(mode: "step", aspect: "9:16")`, and call `open_in_telluma`.
