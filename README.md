---
name: short-explainer-videos
description: Use when making short vertical explainer or tutorial videos (TikTok, Reels, Shorts) with motion graphics, synced captions, SFX, cover and outro, following the creator's own brand kit.
---

# Short explainer videos (motion graphics + captions)

Makes 20 to 60 second vertical videos that teach one idea or one task, step by step. Visuals are built as an animated HTML page, rendered frame by frame, then mixed with voice, music and sound effects.

## 0. Brand kit (fill this in before the first video)
Ask the creator for anything still empty, then reuse it in every video. Never invent a logo, never use another creator's branding.

- Brand / channel name: ____
- Handle: ____
- Tagline or sign-off line (used in outro): ____
- Primary color (hex): ____
- Accent color (hex): ____
- Background color (hex, dark or light): ____
- Heading font (file or Google Font name): ____
- Body / caption font: ____
- Logo file (PNG with transparent background): ____
- Creator photo or cutout for cover and outro (optional): ____
- Voice source: own recording / cloned voice in a TTS tool / no voice (captions + music)
- Language and speaking style (e.g. casual, which English tech words to keep): ____
- Words or topics never to use: ____
- Music style: ____

Save the kit in the project or memory so later videos stay consistent.

## 1. Plan the episode
1. One topic per video. Write a hook for the first 2 seconds: a question or a pain the viewer feels.
2. Write the script in short phrases (one idea per phrase), 25 to 35 seconds when read aloud. End with what is next and a call to follow.
3. Split the script into scenes: hook, 2 to 4 step scenes, result or success, end card.
4. For each scene choose the visual: icon + big word, terminal, browser or app screenshot, diagram, card list.
5. Show the creator the script and scene list before building.

## 2. Voice
- Own recording: quiet room, phone 15 to 20 cm from the mouth, export WAV/M4A (not a compressed chat voice note).
- Cloned voice in a TTS tool: generate from the approved script; write tech words the way they are spoken ("dot", "dash") so the voice reads them right. Only clone the creator's own voice, with their permission.
- No voice: pace the scenes by reading time (about 0.35 s per word, minimum 1.5 s per phrase) and raise the music a little.
- Get word or phrase timestamps (from the TTS tool or by detecting speech segments with ffmpeg silencedetect) so visuals and captions follow the voice.

## 3. Build the visuals (HTML + CSS animation)
- Canvas 1080x1920. Every element animates with CSS keyframes that start at an absolute time (animation-delay in seconds) taken from the phrase timestamps.
- Scenes: absolutely positioned layers that fade or swipe in at their start time and out at their end time.
- Motion: pop-in with a slight overshoot, small camera zooms (1.1 to 1.2 max so text is never cut), swipes between scenes, gentle Ken Burns on backgrounds, a short white flash on hard cuts.
- Icons: line icons (e.g. Lucide) drawn in a hand-sketched style or clean flat style, never emoji inside the video.
- Terminal scenes: commands type in character by character with a key sound every few letters; output appears after.
- Screenshot scenes: real screenshots where allowed; otherwise clean mockups. Zoom to the button being explained, add a cursor, click ring and a highlighted "pop" copy of the button.
- Step label at the top (short, 2 to 5 words) for every step.
- Captions: bottom area, 3 to 4 words at a time, current word highlighted in the accent color, synced to the timestamps.
- Small badge top-left with the series name and episode number, and a progress bar of episodes.
- Backgrounds: brand background color or a blurred, darkened photo; avoid heavy gradients.
- Keep everything inside safe margins: nothing important in the top 200 px or behind the platform's right-side buttons and bottom caption bar.

## 4. Render
1. Open the HTML in a headless browser (Playwright, Chromium) at 1080x1920.
2. For each frame, pause all animations and set their time:
   `for (const a of document.getAnimations()) { a.pause(); a.currentTime = t * 1000; }`
3. Screenshot as JPEG and pipe frames to ffmpeg: `-f image2pipe -framerate 60 -c:v mjpeg -i -` then `-c:v libx264 -crf 16 -pix_fmt yuv420p`.
4. Before a full render, render 8 to 10 preview frames (one per scene) into a contact sheet and check: no cut text, no overlaps with captions, icons visible, steps in the right order.

## 5. Sound
- SFX: whoosh on scene changes, pop on cards and icons, click on button presses, key taps while typing, ding or sparkle on success, a short boom on the hook. Log each SFX time while building the scenes and mix them into one track.
- Music: soft, low under the voice, ducked when the voice speaks (sidechain compression), fade in and out.
- Voice: high-pass around 80 Hz, light compression, slight presence boost.
- Final loudness about -14 LUFS, true peak -1.5 dB, AAC 256k.

## 6. Cover, outro, export
- Cover / thumbnail: series name, episode number, a 2 to 4 word title, one icon, brand colors, optional creator photo. Put it on the first 0.4 seconds of the video so the preview frame is never dark.
- Outro (3 to 4 s): brand sign-off line, logo or photo, handle, short sound. Reuse the same outro on every episode.
- Export MP4, 1080x1920, H.264 + AAC, `-movflags +faststart`. Name files `series_ep0N_topic.mp4`.

## 7. Post
- Title with the words people search for (check the platform's search insights).
- Caption: one-line hook, 3 to 4 steps with check marks, what comes next, "save this" and a comment prompt, then 6 to 9 relevant hashtags.
- Pin a comment with any commands or links viewers need to copy.
- Mix content types over the week: teaching (authority), quick tips (growth), personal story (authenticity), opinions (beliefs), results and client work (proof).

## Rules
- Do not show behind-the-scenes of the tooling unless the creator asks.
- Do not show client data or client work without permission.
- Check every technical fact and command before it goes on screen.
- Do not copy another creator's brand, scripts or footage.
