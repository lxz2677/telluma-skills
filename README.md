# Telluma Skills

Official Agent Skills for **[Telluma](https://telluma.app)** — the infinite-canvas presentation tool for walkthroughs, teaching, and live talks.

Pairs with the built-in **Telluma MCP server** (`Telluma --mcp`) to help AI coding agents design spatial 2D boards (`story_map` / `chapter_map`), vary per-step shot compositions, visually inspect rendered PNG previews, and export standalone offline HTML decks.

## Install via `skills.sh`

Install globally (recommended — auto-discovered by DeepSeek Harness, Codex, Claude Code, Cursor, Antigravity, OpenCode, and more):

```bash
npx skills add lxz2677/telluma-skills -g
```

Or install into the current project only:

```bash
npx skills add lxz2677/telluma-skills
```

## Included Skills

| Skill | Description |
| --- | --- |
| `skills/telluma/` | Core authoring workflow (`SKILL.md`), 3 on-demand style presets under `references/styles/` (`storytelling.md`, `tech-arch.md`, `editorial-manifesto.md`), plus on-demand guides for Remotion/Manim motion cards (`references/motion-remotion.md`) and 9:16 portrait boards (`references/portrait-9-16.md`) |

## Prerequisites

1. Install **[Telluma](https://telluma.app)** on macOS.
2. Connect the **Telluma stdio MCP server** from **Telluma › Settings › AI Agents** (supports one-click setup for Antigravity and Codex, plus universal setup for DeepSeek Harness, Claude Code, Cursor, and any MCP-compatible agent).

## License

[MIT](./LICENSE)
