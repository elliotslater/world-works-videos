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

## Research and fact selection

For factual explainer videos, research the topic on the web before writing, unless the user asks not to. Use an available web-search or browsing tool; never claim to have searched if no such tool is available. If browsing is unavailable, say so plainly and ask whether the user wants a draft based on general knowledge or can provide sources.

1. Search targeted questions about the topic's core mechanism, important context, and any likely misconception. Look for sources with direct evidence, such as primary research, official data, standards, or expert institutions. Use reputable secondary sources to add context.
2. Gather candidate facts from multiple sources. Prefer independent corroboration for important claims; don't treat many copies of one claim as independent evidence. For time-sensitive claims, check publication dates and favor current authoritative sources.
3. Compare candidate facts for evidence quality, source reliability, relevance to the video's main question, clarity for the intended audience, and how well each can be shown visually. Favor facts that explain the mechanism or correct a meaningful misconception. Exclude weak, redundant, tangential, or sensational claims, even if they sound entertaining.
4. Select only the strongest facts that fit the requested length. For a 60–90 second video, usually use about 3–5 core facts; use fewer when the topic is simple. Keep necessary caveats and explain disagreements instead of hiding them.
5. Build the selected facts directly into the narration and map each to a visual beat. Do not add a claim to the script unless the research supports it. Keep analogies clearly recognizable as analogies, not literal explanations.
6. Include a short **Sources** list with source names, links, and the key claim each supports. Place citations next to relevant script beats when that makes verification easier. Never invent sources, links, quotations, or certainty.

## Workflow

1. Identify the topic, audience, platform or format, and requested length from the user's prompt. Ask only if a missing detail would substantially change the result; otherwise use the defaults.
2. Research factual claims and select the most reliable, relevant, and explainable facts using the research process above.
3. Explain the core mechanism accurately before writing the script. Keep important nuance, and distinguish established facts from uncertainty or simplified analogy.
4. Break the explanation into visual beats. Every beat should add information, not merely repeat the narration.
5. Write concise narration with natural spoken rhythm. Avoid unsupported statistics, invented quotations, and misleading claims.
6. Deliver in the format best suited to the request. If the user asks for an actual video, provide the script/storyboard or a video-generation prompt unless a rendering tool is available.

## Default deliverable

For a general request to make a video, provide:

1. **Title and hook**
2. **Narration** divided into timed beats
3. **Visual direction** for each beat, including suggested motion or transitions
4. **On-screen text** only where it helps comprehension
5. **Closing takeaway**
6. **Sources** supporting the selected factual claims

Keep narration and visual directions clearly separate. Timing is approximate; make the script fit the requested duration when one is given. If the user asks only for brainstorming or a fictional video, adapt the deliverable and don't imply factual web research was done.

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

**Sources:** In a real response, list the web sources checked and the claims each one supports; don't invent citations.
