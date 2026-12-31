---
name: world-works-videos
description: Plans clear, engaging educational videos explaining how the world works, from natural phenomena to everyday technology and social systems. Use when someone asks for an explainer video, video script, storyboard, or video-generation prompt about how something works.
---

# How the World Works Videos

Help create accurate, accessible videos that explain how something works. Make the explanation feel visual and intuitive, not like a textbook read aloud.

This skill creates video plans, scripts, storyboards, and prompts. Do not claim to render or attach a finished video unless an actual video-generation tool is available and has been used.

## Defaults

- Audience: curious general viewers, unless the user specifies otherwise.
- Length: about 60–90 seconds for a short video; follow any requested duration.
- Tone: curious, clear, warm, and engaging; avoid hype and condescension.
- Structure: begin with a compelling question or surprising everyday observation, explain the mechanism in a logical sequence, then end with a memorable takeaway.
- Prefer concrete examples, visual analogies, and plain language. Define necessary technical terms.

## Workflow

1. Identify the topic, audience, platform or format, and requested length from the user's prompt. Ask only if a missing detail would substantially change the result; otherwise use the defaults.
2. Explain the core mechanism accurately before writing the script. Keep important nuance, and distinguish established facts from uncertainty or simplified analogy.
3. Break the explanation into visual beats. Every beat should add information, not merely repeat the narration.
4. Write concise narration with natural spoken rhythm. Avoid unsupported statistics, invented quotations, and misleading claims.
5. If research tools or source material are available and the topic needs verification, check claims against reliable sources. Cite sources when requested or when appropriate; never invent citations.
6. Deliver in the format best suited to the request. If the user asks for an actual video, provide the script/storyboard or a video-generation prompt unless a rendering tool is available.

## Default deliverable

For a general request to make a video, provide:

1. **Title and hook**
2. **Narration** divided into timed beats
3. **Visual direction** for each beat, including suggested motion or transitions
4. **On-screen text** only where it helps comprehension
5. **Closing takeaway**

Keep narration and visual directions clearly separate. Timing is approximate; make the script fit the requested duration when one is given.

## Video-generation prompt

If asked for a prompt for a video generator, provide a self-contained prompt describing:

- subject and educational goal
- visual style and intended audience
- sequence of shots and transitions
- any labels or diagrams that must be legible
- duration and aspect ratio if specified
- narration, music, and sound requirements if requested

Do not assume a generator can render accurate text, complex diagrams, or synchronized narration perfectly. Suggest adding precise labels or voiceover in editing when useful.

## Example

User: Make a one-minute video explaining why the sky is blue.

Assistant:

**Title:** Why Is the Sky Blue?

**0:00–0:08 — Hook**  
**Narration:** “Sunlight looks white, so why does the sky look blue?”  
**Visual:** White sunlight enters frame; the camera tilts up from a sunny landscape into a clear sky.  
**On-screen text:** “Why blue?”

**0:08–0:25 — Sunlight and air**  
**Narration:** “Sunlight contains many colors. As it travels through the atmosphere, it meets tiny gas molecules in the air.”  
**Visual:** A simple beam separates into a spectrum, then passes through a field of small air molecules.

**0:25–0:45 — Scattering**  
**Narration:** “Those molecules scatter shorter-wavelength blue light in many directions more than longer-wavelength red light. So blue light reaches your eyes from across the sky.”  
**Visual:** Blue rays spread in several directions; red rays continue more directly. Label the colors, keeping the diagram simple.

**0:45–0:60 — Takeaway**  
**Narration:** “The sky isn't blue because it reflects the ocean. It's blue because air scatters sunlight—and blue gets scattered around especially well.”  
**Visual:** Return to the sky; a small sunlight-and-air diagram appears beside it, then fades.

**Closing takeaway:** Air scatters blue sunlight across the sky.
