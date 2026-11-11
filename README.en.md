<div align="center">

# Claude Motion Skills

**Skills that make Claude produce things that move: animated PowerPoint decks, kinetic-cut videos, and step-by-step animated explainer pages.**

English · [中文](README.md)

![license](https://img.shields.io/badge/license-MIT-blue) ![skills](https://img.shields.io/badge/skills-3-orange) ![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-d97757)

<img src="docs/images/kinetic-cut-video.gif" width="720" alt="kinetic-cut-video demo">

<sub>↑ The 18-second technique reel that ships with <code>kinetic-cut-video</code> (original is 1080p60 with a synthesized soundtrack). It only shows what the engine can do; real videos are designed from scratch for each subject</sub>

</div>

---

Three [Agent Skills](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview). Each one comes with **working code**, not just a prompt:

| Skill | Output | What it does |
|---|---|---|
| [`animated-native-pptx`](skills/animated-native-pptx) | `.pptx` | Every text box, card and icon stays editable. Native animations **play automatically** when you enter a slide. Opens in PowerPoint and WPS |
| [`kinetic-cut-video`](skills/kinetic-cut-video) | `.mp4` | Canvas engine, rendered frame by frame with Playwright. A new full-screen shot every second, with motion blur, bloom, chromatic aberration and a **code-synthesized soundtrack** |
| [`animation-html`](skills/animation-html) | `.html` | A single-file explainer that goes one step at a time: stepper, narration, fullscreen presenter mode, clicker support, plus an **in-browser editor that works like PowerPoint** |

> The skill instructions are written in Chinese. Claude follows them fine whatever language you use, and it writes the content in the language you ask for.

## Demos

### 🎞️ animated-native-pptx

<img src="docs/images/animated-native-pptx.png" alt="animated-native-pptx sample">

- Rise, slide, zoom, wipe, pulse and **motion-path** animations, transitions, and auto-playing background music
- The animations are real `<p:timing>` XML, not embedded video, so the text stays editable
- Sample deck: [`examples/deckkit-demo.pptx`](https://github.com/wmzspace/claude-motion-skills/releases/download/v1.0.0/deckkit-demo.pptx) (download it and start the slideshow)

### 🎬 kinetic-cut-video

<img src="docs/images/kinetic-cut-video-stills.jpg" width="720" alt="kinetic-cut-video stills">

- Starts from a randomized creative brief and the subject's own visual motifs, so shots, camera moves, transitions, palette, type and music are new every time; a "reskin test" catches template reuse before delivery
- The engine supplies impact, motion blur, bloom, chromatic aberration and drawing parts (draw-on paths, noise, staggering, masks, particle assembly of any shape), plus 20+ adaptable shot recipes
- Every frame is a pure function of time, so rendering runs in **parallel and can resume** after an interruption; a 2-minute low-fps preview comes with an automatic QA report (shot-length variety, static stretches, brightness/hue rhythm, a sound on every cut)
- Chinese, English and mixed text all animate glyph by glyph with correct spacing; long English titles are width-fitted and can wrap
- A small numpy synth builds a soundtrack that hits on every cut, with plucks, saw leads, 808 subs, vinyl noise, modes and drum patterns

### 📽️ animation-html

<img src="docs/images/animation-html.gif" width="720" alt="animation-html demo">

- Space to pause, arrow keys to step, `F` for presenter mode, light and dark themes
- Press `E` to edit in the page: drag elements, change text, add shapes, then `Ctrl+S` writes the changes back into the HTML
- Example: [`examples/tcp-handshake_animation.html`](examples/tcp-handshake_animation.html)

## Design principles

- The tool code handles *how things are placed and move*, never *what they look like*: visuals, layout, motion, camera, palette, type, music and copy are designed per piece.
- Against templating: each skill has a `brief.py` that draws a creative direction to break habits; examples are API references only; before delivery, swap the copy for another subject — if the visuals still work, they are a template and get redone.

## Install

> **For the latest version, install from GitHub.** The Tweenkit listing in the Claude plugin directory is on an older release (v1.0.0); later updates, such as English and mixed-script text support, ship only from this repository. Install with the commands below to get the latest version and future updates.

**Claude Code** (installs all three):

```text
/plugin marketplace add wmzspace/claude-motion-skills
/plugin install tweenkit@claude-motion-skills
```

**Manual:**

```bash
git clone https://github.com/wmzspace/claude-motion-skills.git
cp -r claude-motion-skills/skills/* ~/.claude/skills/
```

**Claude.ai / desktop:** zip one skill folder (`zip -r animation-html.zip animation-html`) and upload it on the Skills page in settings.

## Requirements

| Skill | Needs |
|---|---|
| animated-native-pptx | `python3` (`python-pptx`, `Pillow`, `lxml`), `node` + `playwright`; LibreOffice, `pdftoppm` and `ffmpeg` for the visual check |
| kinetic-cut-video | `node` + `playwright` (Chromium), `ffmpeg`, `python3` + `numpy`, a CJK font with heavy weights (e.g. Noto CJK) |
| animation-html | A browser; `playwright` for the self-check screenshots |

## License

[MIT](LICENSE). Issues, PRs, new shot techniques and things you made with these skills are all welcome. If they save you time, a ⭐ helps.
