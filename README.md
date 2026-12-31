# world-works-videos

A Claude skill for creating clear, engaging explainer videos about how the world works.

## What's included

- `world-works-videos/SKILL.md` — the Claude skill instructions, examples, and output formats.

The skill researches factual topics on the web when browsing is available, compares candidate facts and sources, and uses the most reliable and useful findings in the video. It helps create timed narration, visual direction, on-screen text, and prompts for video-generation tools. It does not render video by itself; actual video creation requires a video-generation tool.

## Install in Claude

1. Download the `world-works-videos` folder from this repository.
2. Zip the folder so that `world-works-videos/SKILL.md` is inside the ZIP.
3. In Claude, open **Settings → Capabilities → Skills** and upload the ZIP.
4. Try: “Make a 60-second video explaining how a refrigerator keeps food cold.”
