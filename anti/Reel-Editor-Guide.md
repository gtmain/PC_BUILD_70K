# Reel Editor: Cinematic Motion Typography Engine

Raw Footage ছাড়াই **Voiceover + Style Reference** থেকে Cinematic Motion Typography Video তৈরি করার গাইড। Voiceover-ই হবে ভিডিওর ভিত্তি।

> **Final Formula:** Voiceover + Style Reference + AI Storyboard + Cinematic Typography + Motion Graphics + Sound Design = Final Reel

---

## ১. Project Folder Structure

Antigravity-তে `Reel Editor` নামে একটি Folder তৈরি করো।

```text
Reel Editor/
├── Voiceover/
│   └── narration.mp3
├── Style Reference/
│   ├── reference1.mp4
│   ├── reference2.mp4
│   └── reference3.mp4
├── Script/
│   └── script.txt
├── Assets/
│   ├── Images/
│   ├── Backgrounds/
│   ├── Fonts/
│   ├── Music/
│   └── SFX/
├── Analysis/
│   ├── transcript.txt
│   ├── style-sheet.md
│   ├── storyboard.md
│   └── asset-credits.md
├── Project/
│   └── video-project/
└── Export/
    ├── Preview/
    └── Final/
```

| Folder | কী থাকবে |
|---|---|
| `Voiceover/` | তোমার Narration Audio (MP3 বা WAV) |
| `Style Reference/` | অন্য Creator-এর ভিডিও (শুধু Style বোঝার জন্য) |
| `Script/` | ভিডিওর লেখা |
| `Assets/` | Images, Backgrounds, Fonts, Music, SFX |
| `Analysis/` | AI-এর তৈরি Analysis |
| `Project/` | Editing Project |
| `Export/` | Preview ও Final Video |

---

## ২. Setup Prompts

Prompt পাঁচটি ধারাবাহিকভাবে ব্যবহার করবে।

### Prompt 1: Install Video Editing Engine

```text
You are a professional video editing engine developer.

Set up a complete cinematic typography motion video editing engine in this workspace.

Install and configure:
1. Node.js (current LTS, compatible with HyperFrames)
2. HyperFrames
3. FFmpeg
4. Python 3.12
5. OpenAI Whisper
6. edge-tts (optional, only for generating test voiceovers)

Requirements:
- Check every dependency and verify the installation.
- Create the complete project structure.
- Configure video rendering, audio processing and subtitle generation.
- Configure typography animation.
- Create reusable animation presets.
- Make sure the fonts render the voiceover's language correctly
  (for Bangla, use a font such as Noto Sans Bengali).

IMPORTANT:
This project does not use raw footage.
The primary inputs are voiceover audio and style reference videos.
The engine must generate visuals, typography, motion graphics and
cinematic backgrounds without original footage.

Test all dependencies before finishing.
```

### Prompt 2: Analyze Editing Style

আগে Reference Videos `Style Reference/` Folder-এ রাখো।

```text
Analyze every video inside the Style Reference folder.
Study the complete editing language, scene by scene.

Analyze:
1. Typography design
2. Font families and weights
3. Text animation
4. Kinetic typography
5. Word-by-word captions
6. Cinematic transitions
7. Background design
8. Motion graphics
9. Camera movements
10. Zoom effects
11. Color grading
12. Sound effects
13. Music synchronization
14. Animation timing
15. Visual pacing

Create Analysis/style-sheet.md with detailed animation descriptions,
timing, typography rules, transitions and visual design guidelines.
Also create reusable animation presets.

IMPORTANT:
Use these videos only as visual style references.
Do not reproduce their footage, scripts or content.
```

### Prompt 3: Voiceover Analysis and Storyboard

এটাই সবচেয়ে গুরুত্বপূর্ণ ধাপ। আগে `Voiceover/` Folder-এ নিজের MP3 বা WAV রাখো।

```text
Analyze all audio files inside the Voiceover folder.
Use OpenAI Whisper to transcribe the voiceover with timestamps
for every sentence and word.
If Script/script.txt exists, use it to correct transcription errors.

Analyze:
1. Voiceover duration
2. Speech timing
3. Important keywords
4. Emotional tone
5. Pauses
6. Hook
7. Main story sections
8. Ending

Create:
- Analysis/transcript.txt
- Analysis/storyboard.md

Generate a complete visual storyboard synchronized with the voiceover.

For every scene specify:
- Start time and end time
- Voiceover sentence
- Main typography and supporting text
- Background visuals
- Animation type
- Transition
- Sound effects

Follow the rules in Analysis/style-sheet.md.

IMPORTANT:
Do not require raw footage. Design every scene using cinematic typography,
motion graphics, generated visual assets and animated backgrounds.
```

### Prompt 4: Generate Complete Video

```text
Create a complete cinematic motion typography video using:
1. The voiceover audio
2. Analysis/transcript.txt
3. Analysis/storyboard.md
4. Analysis/style-sheet.md

There is NO raw footage. Generate the entire visual experience from scratch.

VISUAL ELEMENTS:
- Cinematic kinetic typography and animated headlines
- Word-by-word captions and character-by-character reveals
- 3D text effects
- Documentary-style backgrounds
- AI-generated images, if image generation is available
- Animated shapes, plus maps and diagrams when relevant
- Cinematic zoom and camera movement
- Motion blur, film grain, light and shadow effects
- Smooth transitions

AUDIO:
- Preserve the original voiceover.
- Synchronize text with the narration.
- Add background music from Assets/Music.
- Add whoosh, impact and ambient sounds from Assets/SFX.
- Duck background music under the narration.
- If music or SFX files are missing, tell me instead of skipping silently.

TOOLS:
- HyperFrames for video composition
- FFmpeg for rendering
- GSAP for advanced animation where appropriate

VIDEO SETTINGS:
- Resolution: 1080x1920 (9:16)
- FPS: 30
- Format: MP4 (H.264)

EDITING RULES:
- Follow style-sheet.md and storyboard.md.
- Do not create random visuals. Every visual must support the narration.
- Maintain professional cinematic pacing.
- Make the first 3 seconds engaging.
- Use readable typography.
- Avoid repetitive animations.

WORKFLOW:
1. Generate all required assets.
2. Create the video composition.
3. Synchronize the voiceover.
4. Render a low-resolution preview to Export/Preview/.
5. Show me the preview.
6. Wait for my approval.
7. Render the final Full HD video to Export/Final/.
```

---

### Prompt 5: Integrate Earshot, SFXWright and Openverse

Prompt 1-4 দিয়ে Engine তৈরি হওয়ার পর **একবার** এটি চালাও।

| Tool | কী করে | API Key |
|---|---|---|
| [Earshot](https://github.com/Leonxlnx/earshot) | Code দিয়ে Sound Effect তৈরি করে ও শুনে যাচাই করে (Local, CPU) | লাগে না |
| [SFXWright](https://github.com/m4bwav/sfxwright) | Sound পরিকল্পনা, তৈরি, Edit, Check ও Licence-এর হিসাব রাখে | লাগে না |
| [Openverse](https://api.openverse.org/v1/) | খোলা Licence-এর Image ও Audio খোঁজে (Video নেই) | Optional |

```text
Integrate Earshot, SFXWright and the Openverse API into the existing
Reel Editor engine. Preserve the current engine and folder structure.

BEFORE WRITING CODE:
Read the current official documentation of all three tools:
- https://github.com/Leonxlnx/earshot
- https://github.com/m4bwav/sfxwright
- https://api.openverse.org/v1/
Use only commands, endpoints and parameters that you can confirm there.
Review the third-party install steps and tell me what they will install.

1. EARSHOT (sound generation and review)
- Install:
  uv tool install "earshot[mcp] @ git+https://github.com/Leonxlnx/earshot"
- Generate a sound, for example:
  earshot make "a soft success sound" -o Assets/SFX/success.wav
- Use its MCP server (earshot mcp) if this workspace supports MCP.
- It synthesizes sounds in code. Do not treat it as a stock audio library.
- Treat its automated review as a hint, not a final quality verdict.

2. SFXWRIGHT (sound planning, synthesis and checks)
- Clone the repository into Project/tools/, read
  skills/sfxwright/SKILL.md and run its sfx.py script.
- Build a sound list from Analysis/storyboard.md.
- Check which synth recipes exist before using them. If there is no recipe
  for a riser, boom, glitch or transition, use Earshot for that sound.
- Use sfx.py check on generated files.
- ComfyUI generation is optional. Use it only if I already have a server.

3. OPENVERSE (images and audio)
- Search GET /v1/images/ and GET /v1/audio/ with storyboard keywords.
- Anonymous access is enough to start. For higher rate limits, read
  OPENVERSE_CLIENT_ID and OPENVERSE_CLIENT_SECRET from environment variables.
- My videos may be monetized. Accept only CC0, Public Domain Mark and CC BY.
  Reject NC, ND, SA and unclear licenses.
- Check the license on the original source page before using an asset.
- Save images to Assets/Images/, music to Assets/Music/ and sound
  effects to Assets/SFX/.
- Handle rate limits and failed downloads.

CREDITS:
Record every asset in Analysis/asset-credits.md: file name, tool or source,
creator, source URL, license, license URL, attribution text and changes made.

SOUND DESIGN RULES:
- Match SFX to word timestamps, text animations, transitions and impacts.
- Keep SFX and music below the voiceover.
- Do not add a sound to every word.

FALLBACKS:
- If Earshot fails, try SFXWright, then files already in Assets/SFX/.
- If Openverse fails, use local assets or procedural motion graphics.
- Tell me whenever a fallback is used or an asset is missing.

SECURITY:
Never write API keys into source code, logs or Git.

Test each integration separately, then run one short end-to-end preview.
Report what passed and what failed.
```

---

## ৩. Editing Workflow

| Step | তোমার কাজ | AI-এর কাজ |
|---|---|---|
| ১ | Voiceover Upload | Audio Analysis |
| ২ | Reference Upload | Style Analysis |
| ৩ | Script দেওয়া | Storyboard তৈরি |
| ৪ | Editing Prompt দেওয়া | Visual Generation |
| ৫ | Preview দেখা | Video Preview তৈরি |
| ৬ | Approval দেওয়া | Full HD Export |

Style একবার তৈরি হয়ে গেলে, নতুন Reference না দিলে ধাপ ২ আর লাগবে না।

---

## ৪. One-Click Prompt

Setup ও Style Analysis শেষ হলে প্রতিটি নতুন ভিডিওর জন্য এটি ব্যবহার করবে।

```text
Create a new cinematic video using the latest voiceover in Voiceover/
and my established editing style in Analysis/style-sheet.md.

No raw footage is available or required.

1. Analyze the voiceover.
2. Create a timestamped storyboard.
3. List the required visuals and sound effects.
4. Search local Assets/ first, then Openverse.
5. Create missing sound effects with Earshot or SFXWright.
6. Synchronize audio, typography and visual effects.
7. Update Analysis/asset-credits.md.
8. Render a preview to Export/Preview/ using HyperFrames and FFmpeg.
9. Wait for my approval.
10. Export the final 1080p video to Export/Final/.
```

> CC BY Asset ব্যবহার করলে `asset-credits.md` থেকে Credit ভিডিওর Description-এ দেবে।

---

## ৫. অতিরিক্ত Feature (Recommended)

| Feature | সুবিধা |
|---|---|
| AI Image Generation | Voiceover অনুযায়ী Cinematic Images |
| AI Sound Design | Scene অনুযায়ী Sound Effects |
| Smart Typography | গুরুত্বপূর্ণ শব্দের আলাদা Animation |

**মনে রাখবে:** HyperFrames ও FFmpeg নিজেরা AI Image বা Video তৈরি করে না। Image Generation-এর জন্য আলাদা AI Image Generator বা API লাগবে। সেটি না থাকলে Engine Shapes, Gradients, Text এবং Procedural Motion Graphics দিয়ে Visual তৈরি করবে।

এই Setup দিয়ে ৩০–৪৫ সেকেন্ডের YouTube Shorts ও Instagram Reels তৈরি করা যাবে, Raw Footage ছাড়াই।
