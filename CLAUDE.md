# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

---

## Project Overview

This repository contains two integrated components:

1. **Manim Study Sandbox** – The original Manim learning sandbox managed with `uv`.
2. **Manim Learning Web App** – An interactive, browser-based platform that teaches users the Manim library through structured chapters, guided lessons, multiple-choice quizzes, and in-browser coding exercises with live video output.

---

## Tech Stack

### Backend
- **Python** with **FastAPI** (or **Flask**) – serves the API endpoints for executing Manim code
- **Manim >= 0.20.1** – renders scenes server-side and returns video/image output
- **uv** – Python package and environment management

### Frontend
- **React** (with TypeScript) – component-based UI framework
- **Monaco Editor** – VS Code-grade code editor with Python syntax highlighting, IntelliSense-style autocomplete, and inline error display
- **Tailwind CSS** – utility-first styling
- **React Router** – chapter/section navigation
- **Axios / Fetch API** – communicates with the backend execution API

### Infrastructure
- Docker (recommended) for sandboxed, secure Manim execution
- Optional: WebSockets for streaming render progress to the frontend

---

## Reference Documentation

Claude Code **must** consult the official Manim Community documentation when generating learning content, quiz questions, and code examples. The canonical entry point is:

**Tutorials & Guides:** https://docs.manim.community/en/stable/tutorials_guides.html

Key sub-pages to read and incorporate:

| Section | URL |
|---|---|
| Quickstart | https://docs.manim.community/en/stable/tutorials/quickstart.html |
| Output Settings | https://docs.manim.community/en/stable/tutorials/output_and_config.html |
| Building Blocks | https://docs.manim.community/en/stable/tutorials/building_blocks.html |
| Configuration Guide | https://docs.manim.community/en/stable/guides/configuration.html |
| Deep Dive Internals | https://docs.manim.community/en/stable/guides/deep_dive.html |
| Rendering Text & Formulas | https://docs.manim.community/en/stable/guides/using_text.html |
| Adding Voiceovers | https://docs.manim.community/en/stable/guides/add_voiceovers.html |
| FAQ – General Usage | https://docs.manim.community/en/stable/faq/general.html |
| Reference Manual | https://docs.manim.community/en/stable/reference.html |

> **Rule:** All factual claims, API names, method signatures, and code examples must be verified against the official docs before being written into learning content.

---

## Learning Content Structure

The web app must divide all learning material into the following **chapters and sections**. Each section follows a strict three-part format: **Guide → Quiz → Coding Practice**.

---

### Chapter 1 – Getting Started with Manim
> *Source: Quickstart tutorial, Installation docs*

| # | Section Title | Key Concepts |
|---|---|---|
| 1.1 | What is Manim? | History, use cases, community vs. 3b1b versions |
| 1.2 | Your First Scene | `Scene`, `construct()`, `self.play()`, `self.add()` |
| 1.3 | Running Manim | CLI flags (`-pql`, `-pqm`, `-pqh`), output directories |
| 1.4 | Output & Configuration | `media/` folder structure, `manim.cfg`, `ManimConfig` |

---

### Chapter 2 – Manim's Building Blocks
> *Source: Building Blocks tutorial, Reference – Mobjects*

| # | Section Title | Key Concepts |
|---|---|---|
| 2.1 | Mobjects Overview | `Mobject`, `VMobject`, `VGroup`, object hierarchy |
| 2.2 | Basic Shapes | `Circle`, `Square`, `Rectangle`, `Triangle`, `Polygon`, `Line`, `Arrow`, `Dot` |
| 2.3 | Positioning & Layout | `.move_to()`, `.shift()`, `.next_to()`, `.align_to()`, `UP/DOWN/LEFT/RIGHT` constants |
| 2.4 | Styling Mobjects | `.set_color()`, `.set_fill()`, `.set_stroke()`, opacity, `color` constants |
| 2.5 | Grouping & VGroup | `VGroup`, `arrange()`, `submobjects` |

---

### Chapter 3 – Animations
> *Source: Building Blocks tutorial, Reference – Animations*

| # | Section Title | Key Concepts |
|---|---|---|
| 3.1 | Core Animation Methods | `self.play()`, `self.wait()`, `self.add()`, `self.remove()` |
| 3.2 | Creation Animations | `Create`, `Write`, `DrawBorderThenFill`, `FadeIn`, `FadeOut`, `GrowFromCenter` |
| 3.3 | Transform Animations | `Transform`, `ReplacementTransform`, `TransformMatchingShapes`, `MoveToTarget` |
| 3.4 | Indication Animations | `Indicate`, `Flash`, `Circumscribe`, `Wiggle`, `FocusOn` |
| 3.5 | Composing Animations | `AnimationGroup`, `LaggedStart`, `Succession`, `lag_ratio` |
| 3.6 | Rate Functions | `rate_functions` module, `smooth`, `linear`, `there_and_back`, custom lambdas |

---

### Chapter 4 – Text and Mathematical Formulas
> *Source: Rendering Text & Formulas guide*

| # | Section Title | Key Concepts |
|---|---|---|
| 4.1 | Rendering Plain Text | `Text`, `MarkupText`, `Paragraph`, font styling |
| 4.2 | LaTeX with Manim | `MathTex`, `Tex`, LaTeX syntax basics, `substrings_to_isolate` |
| 4.3 | Animating Equations | `TransformMatchingTex`, `Write` on `MathTex`, equation morphing |
| 4.4 | Text Utilities | `BulletedList`, `Title`, `Underline`, `SurroundingRectangle` |

---

### Chapter 5 – Graphing & Coordinate Systems
> *Source: Reference – Mobjects/graphing*

| # | Section Title | Key Concepts |
|---|---|---|
| 5.1 | Number Lines & Axes | `NumberLine`, `Axes`, `plot()`, `get_graph_label()` |
| 5.2 | Function Graphs | `FunctionGraph`, `ParametricFunction`, `ImplicitFunction` |
| 5.3 | Advanced Coordinate Systems | `NumberPlane`, `ComplexPlane`, `PolarPlane`, `ThreeDAxes` |
| 5.4 | Bar Charts & Probability | `BarChart`, `SampleSpace` |

---

### Chapter 6 – Advanced Scenes & Cameras
> *Source: Deep Dive guide, Reference – Scenes & Cameras*

| # | Section Title | Key Concepts |
|---|---|---|
| 6.1 | Updaters | `add_updater()`, `ValueTracker`, `always_redraw()` |
| 6.2 | Moving Camera | `MovingCameraScene`, `camera.frame`, zooming and panning |
| 6.3 | 3D Scenes | `ThreeDScene`, `ThreeDCamera`, `Sphere`, `Cube`, `Surface`, `phi`/`theta` |
| 6.4 | Zoomed Scenes | `ZoomedScene`, zoomed display configuration |

---

### Chapter 7 – Configuration & Best Practices
> *Source: Configuration guide, Output Settings tutorial, FAQ*

| # | Section Title | Key Concepts |
|---|---|---|
| 7.1 | CLI Deep Dive | All CLI flags, custom output naming, GIF export |
| 7.2 | Config Files | `manim.cfg`, per-project vs. global config |
| 7.3 | Performance & Quality | Quality presets, frame rate, resolution tradeoffs |
| 7.4 | FAQ & Common Pitfalls | LaTeX errors, missing dependencies, media path issues |

---

## Section Format Specification

Every section **must** render three consecutive blocks in this exact order:

### 1. 📖 Guide
- Structured explanation of the topic sourced from official Manim docs
- Includes:
  - Conceptual explanation with visuals or diagrams where relevant
  - Annotated, runnable code snippets (displayed read-only in the editor with syntax highlighting)
  - Key API tables (class names, method signatures, parameters)
  - Links to the relevant official documentation page

### 2. 🧠 Quiz (Single-Choice)
- Minimum **3, maximum 6** single-choice questions per section
- Questions must test:
  - Conceptual understanding (e.g., "What does `ReplacementTransform` do differently from `Transform`?")
  - Syntax recall (e.g., "Which method adds a Mobject to the scene without animation?")
  - Common error scenarios (e.g., "What happens if you call `self.play()` without any arguments?")
- Each question has **4 answer choices** (A–D)
- Immediate feedback on selection: correct answer highlighted in green, wrong in red, with a short explanation
- Track score per section and chapter

### 3. 💻 Coding Practice
- 1–3 progressive coding challenges per section
- Each challenge includes:
  - **Task description** – clear instructions on what to implement
  - **Starter code** – pre-filled boilerplate with `# TODO` comments
  - **Solution reveal button** – hidden until the user attempts the exercise
- Editor capabilities (Monaco Editor):
  - Python syntax highlighting
  - Auto-indentation and bracket matching
  - Basic Python + Manim-specific autocomplete (Mobject names, animation classes)
  - Inline error display (backend stderr surfaced as red underlines / console output)
- **Run button** → sends code to backend API → renders Manim scene → returns video URL
- **Video player** embedded on the page directly below the editor; plays the rendered MP4 automatically upon completion
- Show render logs/errors in a collapsible console panel below the editor

---

## Backend API Specification

### `POST /api/render`
Executes user-submitted Manim code and returns a video URL.

**Request body:**
```json
{
  "code": "from manim import *\n\nclass MyScene(Scene):\n    def construct(self):\n        ...",
  "scene_name": "MyScene",
  "quality": "l"
}
```

**Response (success):**
```json
{
  "status": "success",
  "video_url": "/media/videos/MyScene/480p15/MyScene.mp4",
  "render_time_seconds": 3.2
}
```

**Response (error):**
```json
{
  "status": "error",
  "stderr": "NameError: name 'Circl' is not defined",
  "traceback": "..."
}
```

**Implementation notes:**
- Execute Manim in a **sandboxed subprocess** with a strict timeout (default: 60 seconds)
- Restrict file system access – write only to a temp directory per request
- Sanitize inputs; reject code containing `import os`, `import subprocess`, `open(`, `exec(`, `eval(` etc.
- Auto-detect the scene class name from the submitted code if `scene_name` is not provided
- Clean up temp files after serving the video

### `GET /api/health`
Returns backend status, Manim version, and LaTeX availability.

---

## Frontend UI/UX Requirements

### Navigation
- Left sidebar: collapsible chapter/section tree
- Top progress bar showing overall course completion percentage
- Breadcrumb trail (Chapter → Section)
- "Previous" / "Next" section buttons at bottom of each page

### Editor (Monaco)
- Language: `python`
- Theme: `vs-dark` (default), toggleable to `vs-light`
- Font size: 14px (user-adjustable)
- Minimap: disabled by default
- Word wrap: on
- Tab size: 4 spaces
- Keyboard shortcut: `Ctrl+Enter` / `Cmd+Enter` to run code

### Video Player
- HTML5 `<video>` element with controls
- Auto-play on render completion
- Download button for the generated MP4
- Aspect ratio: 16:9, max width: 854px

### Quiz Component
- One question displayed at a time with animated transitions
- Progress indicator: "Question 2 of 4"
- Score summary at the end with "Retry" and "Continue" options

### Progress Tracking
- Store per-section completion state in `localStorage`
- Visual checkmarks on completed sections in the sidebar
- Chapter-level progress rings

---

## Project Structure (Target)

```
manim-learn/
├── backend/
│   ├── main.py                  # FastAPI app entry point
│   ├── router/
│   │   └── render.py            # /api/render endpoint
│   ├── services/
│   │   ├── executor.py          # Sandboxed Manim subprocess runner
│   │   └── sanitizer.py        # Code safety checks
│   ├── media/                   # Temp rendered output (gitignored)
│   └── pyproject.toml           # Backend Python deps (manim, fastapi, uvicorn)
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── Editor/          # Monaco Editor wrapper
│   │   │   ├── VideoPlayer/     # HTML5 video + controls
│   │   │   ├── Quiz/            # Single-choice quiz engine
│   │   │   ├── Guide/           # Markdown/MDX lesson renderer
│   │   │   └── Sidebar/         # Chapter/section navigation tree
│   │   ├── pages/
│   │   │   ├── Home.tsx         # Landing / course overview
│   │   │   └── Section.tsx      # Guide + Quiz + Practice layout
│   │   ├── content/             # All learning content (JSON or MDX)
│   │   │   ├── chapter1/
│   │   │   ├── chapter2/
│   │   │   └── ...
│   │   ├── hooks/
│   │   │   ├── useRender.ts     # API call + polling logic
│   │   │   └── useProgress.ts   # localStorage progress tracker
│   │   └── App.tsx
│   ├── package.json
│   └── vite.config.ts
│
├── CLAUDE.md                    # This file
├── pyproject.toml               # Root uv project (Manim dev sandbox)
└── uv.lock
```

---

## Content Authoring Rules for Claude Code

1. **Always fetch and read** the relevant official docs page before writing any learning content for a section.
2. **All code examples must be tested** – mentally trace execution and verify correctness against the Manim API.
3. **Quiz distractors must be plausible** – wrong answers should reflect real common mistakes, not obviously absurd options.
4. **Coding challenges must be achievable** – starter code should be complete enough that a beginner can fill in the blanks within 10–15 minutes.
5. **Do not invent API names** – if unsure whether a method exists, check the Reference Manual at https://docs.manim.community/en/stable/reference.html.
6. **Content tone**: clear, encouraging, example-driven. Avoid jargon without explanation.

---

## Common Commands

### Environment Management (uv)

```bash
# Install all dependencies
uv sync

# Add a backend dependency
uv add fastapi uvicorn

# Add a frontend dev dependency (run from frontend/)
npm install

# Lock dependencies
uv lock
```

### Running the Backend

```bash
cd backend
uvicorn main:app --reload --port 8000
```

### Running the Frontend

```bash
cd frontend
npm run dev
```

### Running Manim (Standalone Dev)

```bash
# Low quality preview for fast iteration
manim -pql <file.py> <SceneClass>

# Medium quality
manim -pqm <file.py> <SceneClass>

# High quality final render
manim -pqh <file.py> <SceneClass>

# Export as GIF
manim -pql --save_as_gif <file.py> <SceneClass>

# Check Manim environment health
manim checkhealth
```

---

## Security Considerations

- **Never** execute arbitrary user code outside a sandboxed environment
- Use `subprocess` with `timeout`, `cwd` isolation, and resource limits (`ulimit` or Docker)
- Maintain an **allowlist** of safe Manim imports; block `os`, `sys`, `subprocess`, `socket`, `shutil`, etc.
- Serve rendered media from a dedicated static directory, not from the execution temp directory
- Rate-limit the `/api/render` endpoint to prevent abuse

---

## Dependencies

### Backend
- Python >= 3.12
- Manim >= 0.20.1
- FastAPI >= 0.110.0
- Uvicorn >= 0.29.0
- Additional: LaTeX distribution (TeX Live or MiKTeX) for `MathTex`/`Tex` support

### Frontend
- Node.js >= 20
- React >= 18
- TypeScript >= 5
- Monaco Editor (`@monaco-editor/react`)
- React Router >= 6
- Tailwind CSS >= 3
- Axios

See `pyproject.toml` (backend) and `frontend/package.json` for full locked dependency specifications.
