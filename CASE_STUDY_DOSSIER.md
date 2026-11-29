# FieldScribe / Ethnix: Complete Project Case Study & AI Design Prompt Dossier

> **Author & Creative Director:** Yash (Fashion Communication, NIFT Hyderabad)  
> **Project Title:** *FieldScribe / Ethnix — Dual-Track Fieldwork & Ethnography Companion*  
> **Course / Context:** Information Architecture 2026, National Institute of Fashion Technology (NIFT)  
> **Purpose of this File:** Complete single-source-of-truth documentation to feed into Claude / AI Design agents for generating expansive, high-end presentation decks, Figma files, or Behance case studies.  
> **Data Integrity Policy:** 100% grounded in actual research and created prototypes. Zero synthetic survey statistics (no fake percentages, no fake jury approvals).

---

## 1. Executive Summary & Problem Breakdown

### 1.1 Project Vision
Fieldwork in cultural documentation, craft ethnography, and design research is chaotic and multi-sensory. Design students and ethnographers operate between two distinct spheres:
1. **The Qualitative Sphere:** Oral histories, artisan life accounts, tacit knowledge, gestures, workshop ambience, and technique nuance.
2. **The Quantitative Sphere:** Loom measurements, yarn counts, production duration, wage distribution, raw material costs, and sample tallies.

### 1.2 Core Friction Points in Current Fieldwork
* **Multi-Source Fragmentation:** Audio recorded on voice memos, visual documentation scattered across 400 camera-roll photos, physical notes in a spiral diary, and measurements scribbled on scrap margins. Connecting photo #247 to artisan quote #12 days later causes severe cognitive overload.
* **Intrusive Hardware vs. Cultural Rapport:** Staring down into a smartphone to type notes breaks eye contact and trust with traditional artisans working on pit-looms.
* **Acoustic Noise in Craft Clusters:** Handloom workshops produce continuous high-decibel noise (rhythmic loom clatter at 60 bpm, Asu winding wheel clicks), making standard voice transcription tools fail.
* **Synthesis Mountain:** Transforming 50 hours of raw field data into structured case studies, comparative tables, and publications without losing context.

---

## 2. Complete Screen Navigation & App Architecture

The app follows a strict **Hub-and-Spoke Information Architecture**. Everything is grouped under isolated cluster database containers.

```
┌────────────────────────────────────────────────────────────────────────┐
│ SCREEN 1: PROJECT & CLUSTER DATABASE SELECTOR                          │
│ • Select Active Cluster Database (e.g., "Pochampally Ikat")            │
│ • Archived Clusters (e.g., "Cheriyal Scroll Painting")                 │
│ • Action: [+ Add New Repository / Database]                            │
└──────────────────────────────────┬─────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────┐
│ SCREEN 2: PROJECT COMMAND HUB (THE 4 ARCHIVAL QUADRANTS)               │
│ • Top Bar: Cluster Title ("Pochampally Ikat") + "Offline Local" Status │
├──────────────────────────┬─────────────────────────────────────────────┤
│ Q1: VISUAL BANK          │ Q2: AUDIO & TELEPROMPTER                    │
│ [gallery.ikat]           │ [audio.ikat]                                │
│ • 3×3 Grid Viewfinder    │ • Pixel Recorder Style (Waveform vs. Text)  │
│ • Dual-mode Photo/Video  │ • Live Teleprompter (< > navigation)        │
│ • Slide-out side gallery │ • Snap Photo from Audio & Return            │
├──────────────────────────┼─────────────────────────────────────────────┤
│ Q3: FILE DIRECTORY       │ Q4: NOTES & DATA ARCHIVE                    │
│ [files.ikat]             │ [notes.ikat]                                │
│ • Google Files grid      │ • Google Keep card grid                     │
│ • Folders: Visual, Audio,│ • Card types: .xl, word.txt, .txt           │
│   Notes, Reference PDFs  │ • Rich Note Editor with [ B ] bolding tool  │
│ • Audio: Playback-only   │ • Floating (+) create note button           │
└──────────────────────────┴─────────────────────────────────────────────┘
```

---

## 3. Deep-Dive Screen Specifications & Behavioral Logic

### Screen 1: Project & Cluster Database Selector
* **Purpose:** High-level vault managing distinct field research projects.
* **Key Elements:**
  * User profile button and system settings.
  * Active project cards showing cluster name, active status badge, and contained repositories (`audio.ikat`, `gallery.ikat`, `notes.ikat`).
  * Archived cluster cards (e.g., *Cheriyal Painting*).
  * **Add New Repository / Database Button:** Triggers modal to create a new cluster with Database Title, Craft Focus, and Geographic Region inputs.

### Screen 2: Project Command Hub (4 Archival Quadrants)
* **Purpose:** Tactical one-handed operational launchpad for field research.
* **Header:** Cluster Title breadcrumb + green "Offline Local" pulse indicator (zero cloud dependency during remote cluster visits).
* **Quadrant Cards:**
  * **Q1 (Top-Left): Visual Bank (`gallery.ikat`)** — Launches camera interface.
  * **Q2 (Top-Right): Audio & Prompter (`audio.ikat`)** — Launches Pixel-style recording studio with inquiry prompter.
  * **Q3 (Bottom-Left): File Directory (`files.ikat`)** — Launches folder-based data archive.
  * **Q4 (Bottom-Right): Notes & Data (`notes.ikat`)** — Launches multi-format notes & spreadsheet grid.

### Screen 2-A: Audio Library & Teleprompter HUD (`audio.ikat`)
* **Purpose:** Non-intrusive oral history recording while maintaining eye contact with artisans.
* **Layout & Behavioral Rules (from Yash's Sketches):**
  * **Google Pixel Dual Switcher:** Toggle between **Waveform View** and **Transcription View**.
    * *Waveform:* Animated amber/honey frequency bars. When paused, color and motion freeze.
    * *Transcription:* Clean timestamped text segments (e.g., `00:15`, `01:42`, `03:10`). No fictitious long quotes; strictly timestamped notes.
  * **Teleprompter Zone:**
    * Displays questions loaded directly from the Notes App.
    * **Strict Rule:** Navigated **only with `<` and `>` arrow icons**. No text labels like "Next" or "Previous".
  * **Thumb Zone Controls:**
    * **`+ Timestamp Note`:** Opens bottom modal to log quick observations bound to the exact audio second.
    * **Center Master Shutter (`❚❚ REC`):** Large tactile pause/record toggle.
    * **`Snap Photo ↗`:** Deep-links directly to the Camera Viewfinder (Screen 2-B). Pauses audio in the background, attaches captured photo to the active audio timestamp, and displays a prominent return banner to bring the researcher back into the audio HUD.
  * **Save Flow:** Tapping `Save` opens a modal with a file rename input (e.g., `Ramulu_TieDye_01.m4a`), audio player preview bar, and confirmation button.

### Screen 2-B: Camera & Visual Directory (`gallery.ikat`)
* **Purpose:** Contextual visual documentation without orphan photos.
* **Layout & Behavioral Rules (from Yash's Sketches):**
  * **Viewfinder:** 3×3 Rule-of-Thirds composition grid with exposure guides and subject tag badge (*e.g., "Subject: Loom Reed & Shuttle"*).
  * **Return-to-Audio Banner:** Displays when navigated from an active audio session: *"🎙️ Audio session paused in background — Return ↩"*.
  * **Dual-Mode Shutter Behavior:**
    * **Photo Mode:** Shutter button is solid **white circle** (`#FDFCFA`). Tapping clicks an instant photo.
    * **Video Mode:** Shutter button switches to a **red recording circle** (`#F04E23`).
  * **Mode Switcher (Bottom-Right):**
    * When in Photo Mode, the button displays a **Video Camera icon** (indicating tap to switch to video).
    * When in Video Mode, the button displays a **Still Camera icon** (indicating tap to switch back to photo).
  * **Gallery Thumbnail (Bottom-Left):**
    * Displays thumbnail with total count badge (`36`).
    * Tapping opens a **Slide-Over Gallery Drawer from the side** (based on Sketch 4), allowing quick review of cluster images without leaving the camera screen.

### Screen 3: File Directory (`files.ikat` — Google Files Style)
* **Purpose:** System-level storage and triage for all research media and documents.
* **Layout & Behavioral Rules (from Yash's Sketches):**
  * Displayed as a clean 2-column **folder grid** inspired by Google Files:
    1. `VISUAL GALL` (36 image files)
    2. `NOTES` (5 documents)
    3. `AUDIO FILES` (4 audio recordings)
    4. `PDFS & REFS` (Preloaded monographs, GI registry certificates, cluster maps)
  * Tapping any folder opens the folder contents modal with file cards.
  * **Strict Playback Rule for Audio Files:**
    * When opening an archived recording from the File Directory, the modal is **strictly a player** (play/pause scrubber, skip $\pm5\text{s}$, duration, transcript reference).
    * **NO SAVE BUTTON:** Unlike the live recorder, archived files are already saved in the database. There is only a `Done` / `Close` button.

### Screen 4: Notes & Data Archive (`notes.ikat` — Google Keep Style)
* **Purpose:** Mixed-format qualitative notebooks, quantitative spreadsheets, and inquiry lists.
* **Layout & Behavioral Rules (from Yash's Sketches):**
  * 2-column card grid labeled with file extension badges:
    * `.xl` (Green badge): Numeric sheets (*e.g., `Yarn_Count.xl` — 84 ends/in reed, ₹4800 silk cost, 42 hrs*).
    * `word.txt` (Blue badge): Formatted field interviews (*e.g., `Ramulu_Interview` — north lighting, 60 bpm shuttle*).
    * `.txt` (Honey badge): Raw process observations (*e.g., `Dye_Formulas.txt` — myrobalan mordant ratios*).
    * `.txt` (Orange badge): `Inquiry_Prompts` (the source feed that populates the live audio teleprompter).
  * **Floating `(+)` Action Button:** Pinned to the bottom-right corner.
  * **Live Note Editor Modal:**
    * File format selector: `word.txt` / `.txt` / `.xl`.
    * Title field.
    * **Formatting Toolbar with `[ B ]` Bold Tool:** Researcher selects text and clicks `B` to bold key craft terminology.
    * Rich content area and Discard / Save buttons.

---

## 4. Primary Research Sketches & Visual References

The app architecture was derived directly from Yash's spiral-bound fieldwork sketchbook drawings:

| Sketch Name | File Reference | Core Architecture Defined |
| :--- | :--- | :--- |
| **Sketch 1: Audio & Camera HUD** | [`sketch_audio_camera.jpg`](file:///c:/Users/blazy/OneDrive/%E6%96%87%E4%BB%B6/Yash_BD-24-112/figma_case_study/sketches/sketch_audio_camera.jpg) | 3×3 camera grid, notification banner, shutter + video toggle, audio switcher (waveform vs. transcription with timestamps only). |
| **Sketch 2: Notes Grid & Editor** | [`sketch_notes_grid.jpg`](file:///c:/Users/blazy/OneDrive/%E6%96%87%E4%BB%B6/Yash_BD-24-112/figma_case_study/sketches/sketch_notes_grid.jpg) | 2-column card layout, format pills (`.xl`, `word.txt`, `.txt`), floating `(+)` new note button, rich note creation modal with formatting. |
| **Sketch 3: File Directory** | [`sketch_file_directory.jpg`](file:///c:/Users/blazy/OneDrive/%E6%96%87%E4%BB%B6/Yash_BD-24-112/figma_case_study/sketches/sketch_file_directory.jpg) | Google Files folder layout (`VISUAL GALL`, `notes`, `Audio files`, `pdfs & refs`), folder containment hierarchy. |
| **Sketch 4: Field Rules & Workflows** | [`sketch_rules_notes.jpg`](file:///c:/Users/blazy/OneDrive/%E6%96%87%E4%BB%B6/Yash_BD-24-112/figma_case_study/sketches/sketch_rules_notes.jpg) | Hand-notated behavioral rules: switch between video/photo, slide-out gallery on side, audio color/motion freeze on pause, timestamp notes, photo snap deep-link from audio and return, rename preview on save. |

---

## 5. Design Tokens & Visual Language

* **Design Philosophy:** Luxury editorial meets field utilitarianism. High-contrast dark mode optimized for outdoor glare and dim weaver pit-sheds.
* **Color Palette:**
  * `Dyn Black` (`#121212`): Master background, eliminates eye fatigue.
  * `Surface Dark` (`#1C1C1E`): Base card container layer.
  * `Surface Elevated` (`#262629`): Modals, toolbars, and floating cards.
  * `Border Subtle` (`#2C2C2E` / `#38383A`): 1px geometric borders.
  * `Honey Beige` (`#F7EEDB`): Primary editorial text and branding accent.
  * `Egg Liqueur` (`#D8C8B0`): Muted secondary labels.
  * `Apocalypse Orange` (`#F04E23`): Primary operational action, record button, audio tags.
  * `Active Green` (`#34C759`): Live system status, online/offline pill, spreadsheet tag.
  * `Chalk White` (`#FDFCFA`): High-legibility titles and photo mode shutter.
* **Typography:**
  * **Headings & Editorial Accents:** *Newsreader* (Serif, italic elegance).
  * **Body & UI Elements:** *Plus Jakarta Sans* (Clean, legible geometric sans).
  * **Timestamps, Tags & Data Tables:** *Space Mono* (Technical ethnographic precision).

---

## 6. Full User Flow & Relational Data Bindings

```mermaid
sequenceDiagram
    autonumber
    actor User as Yash (Researcher)
    participant S1 as Screen 1 (DB Selector)
    participant Hub as Screen 2 (Command Hub)
    participant Aud as Q2 (Audio HUD)
    participant Cam as Q1 (Camera)
    participant Notes as Q4 (Notes & Data)
    participant Files as Q3 (File Directory)

    User->>S1: Select "Pochampally Ikat" database
    S1->>Hub: Open 4-Quadrant Command Center
    User->>Notes: Draft 5 Inquiry Questions in Inquiry_Prompts.txt
    Notes-->>Aud: Push questions directly into Live Teleprompter
    User->>Hub: Tap Q2 (Audio HUD)
    User->>Aud: Tap [ ❚❚ REC ] to start audio recording
    Aud->>Aud: Render live waveform + dialect transcription
    User->>Aud: Step through questions using [ < ] [ > ] icons
    User->>Aud: Tap "Snap Photo ↗"
    Aud->>Cam: Jump to Viewfinder (pauses audio, passes timestamp)
    User->>Cam: Snap warp reed photo
    Cam-->>Files: Auto-deposit image into gallery.ikat
    Cam->>Aud: Tap "Return ↩" to resume audio recording
    User->>Aud: Tap Save -> Rename file "Ramulu_TieDye_01.m4a"
    Aud-->>Files: Auto-deposit audio into audio.ikat
    User->>Files: Open File Directory -> Audio folder
    Files->>Files: Open Playback modal (playback-only, NO save button)
    User->>Notes: Tap (+) -> Create note -> Bold key terms with [ B ] -> Save
    Notes-->>Files: Auto-deposit note into notes.ikat
```

---

## 7. Master AI Design Prompt (Copy & Paste for Claude / Generative Models)

To use Claude or other AI models to generate complete Figma decks, expanded Behance strips, or full application code, paste the following prompt:

```markdown
You are a World-Class Principal Product Designer and Design Systems Architect working on a high-profile case study presentation for Figma and Behance.

### Project Context:
- **Title:** FieldScribe / Ethnix — Dual-Track Fieldwork & Ethnography Companion
- **Client & Creative Director:** Yash, Fashion Communication student at NIFT Hyderabad
- **Design Context:** Information Architecture 2026, National Institute of Fashion Technology
- **Theme:** Pochampally Ikat craft cluster documentation, Telangana, India
- **Aesthetic:** Editorial dark-mode, obsidian background (#121212), honey-beige serif headings (Newsreader), apocalypse orange accents (#F04E23), technical monospace labels (Space Mono), angled floating device mockups with realistic drop shadows.

### Strict Data Integrity Rules:
1. DO NOT fabricate survey percentages, jury approval metrics, or fake quotes.
2. Ground all presentation slides in the actual built features and real field conditions (loom noise at 60 bpm, Asu winding, pit-loom clatter, rubber binding for alizarin dye).
3. Embed and reference the designer's actual spiral-bound sketchbook drawings (Audio/Camera HUD, Notes Grid, File Directory, Field Rules).

### Application Architecture to Present:
- **Screen 1: Project Database Selector:** High-level archive manager with "+ Add New Repository / Database" modal.
- **Screen 2: Project Command Hub:** 4-quadrant tactile launchpad (Q1 Visual Bank, Q2 Audio HUD, Q3 File Directory, Q4 Notes Archive) with "Offline Local" status.
- **Screen 2-A: Audio & Teleprompter HUD:** Google Pixel-style switcher (Waveform vs. Transcription with timestamps), question teleprompter navigated strictly with '<' and '>' arrow icons, "+ Timestamp Note" button, center master shutter, "Snap Photo ↗" deep-link, and rename preview save modal.
- **Screen 2-B: Camera & Visual Directory:** 3×3 Rule-of-Thirds grid, "Audio paused in background" return banner, dual-mode shutter (solid white for photo, red for video), bottom-right icon switcher (shows video icon in photo mode, photo icon in video mode), and slide-out side gallery drawer.
- **Screen 3: File Directory (Google Files style):** Folder grid (VISUAL GALL, NOTES, AUDIO FILES, PDFS & REFS). Dedicated audio playback modal that is strictly for playback with NO save option.
- **Screen 4: Notes & Data Grid (Google Keep style):** Card grid with format pills (.xl, word.txt, .txt, teleprompter prompts), floating (+) button, and rich note editor with a dedicated [ B ] bolding button.

### Required Deliverable:
Create an expansive, multi-section design presentation (or editable Figma SVG strip / code prototype) that covers:
1. Project Hero & Overview with angled device mockups.
2. Problem Breakdown & Qualitative vs. Quantitative duality.
3. Primary Ideation Sketches showing the original spiral drawings.
4. User Persona & Empathy Map (Fashion Communication field researcher).
5. Information Architecture Sitemap & Relational Taxonomy.
6. Detailed Screen-by-Screen walkthrough with macro UI callouts for all 6 screens.
7. End-to-End User Flowchart with decision diamonds.
8. Design System Tokens (Color swatches, Typography scales, Vector icons).
```

---

## 8. Directory & File Inventory

All workspace assets created and maintained for this project:

```
c:\Users\blazy\OneDrive\文件\Yash_BD-24-112\
├── index.html                       # Master interactive high-fidelity web prototype
├── PRODUCT_SPEC.md                  # Comprehensive product specification
├── UX_RESEARCH.md                   # Problem narrative & qualitative/quantitative matrix
├── USER_JOURNEY.md                  # Empathy map & field researcher journey
├── IA_SPEC.md                       # Information architecture & relational taxonomy
├── WIREFRAMES.md                    # Low-fidelity layouts & technical wireframes
├── DESIGN_SYSTEM.md                 # Design tokens, color system & type scales
├── STRESS_MATRIX.md                 # Field environment stress tests & mitigations
├── instruction.md                   # Collaboration contract & stage-gate protocol
├── CASE_STUDY_DOSSIER.md            # THIS FILE (Comprehensive prompt & case study spec)
└── figma_case_study/                # Figma delivery package
    ├── index.html                   # Clipboard bridge & preview tool for Figma
    ├── behance_case_study.svg       # Full continuous 1920x7200 Behance scroll strip
    ├── board_01_hero.svg            # 16:9 Slide 01: Hero & Overview
    ├── board_02_problem_solution.svg# 16:9 Slide 02: Problem vs. Solution
    ├── board_03_design_process.svg  # 16:9 Slide 03: Process & Timeline
    ├── board_04_role_strategy.svg   # 16:9 Slide 04: Role & Strategy
    ├── board_05_ideation_sketches.svg # 16:9 Slide 05: Primary Ideation Sketches
    ├── board_06_user_persona.svg    # 16:9 Slide 06: User Persona
    ├── board_07_empathy_map.svg     # 16:9 Slide 07: Empathy Map
    ├── board_08_user_journey_map.svg# 16:9 Slide 08: User Journey Map
    ├── board_09_style_guide.svg     # 16:9 Slide 09: Style Guide & Tokens
    ├── board_10_information_architecture.svg # 16:9 Slide 10: Information Architecture
    ├── board_11_user_flow.svg       # 16:9 Slide 11: User Flowchart
    ├── board_12_ui_mockup_grid.svg  # 16:9 Slide 12: UI Mockup Grid
    └── sketches/                    # Yash's actual notebook sketches
        ├── sketch_audio_camera.jpg
        ├── sketch_notes_grid.jpg
        ├── sketch_file_directory.jpg
        └── sketch_rules_notes.jpg
```
