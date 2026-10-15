# Phase 4: User Flows & Low-Fidelity Wireframe Specification (`WIREFRAMES.md`)

> **Project Title:** *FieldScribe / Ethnix (Exploratory Research Companion)*  
> **Product Lead & Creative Director:** Yash (Fashion Communication, NIFT Hyderabad)  
> **Technical Project Architect:** AI Collaborator  
> **Lifecycle Stage:** Phase 4 — User Flows & Low-Fidelity Wireframes

---

## 1. End-to-End User Task Flows

```mermaid
flowchart TD
    subgraph Flow1["Flow A: Pre-Field Setup"]
        A1["Open App (Screen 1)"] --> A2["Select / Create Project Folder"]
        A2 --> A3["Command Hub (Screen 2)"]
        A3 --> A4["Open Notes Module (Q4)"]
        A4 --> A5["Draft Interview Questionnaire & Visual Checklist"]
        A5 --> A6["Store Preloaded Reference PDFs in File Directory (Q3)"]
    end

    subgraph Flow2A["Flow B-1: In-Field Audio & Teleprompter"]
        B1["Open Audio Library (Q2)"] --> B2["Load Questions & Checklist into Teleprompter"]
        B2 --> B3["Tap Master Record [ ❚❚ REC ]"]
        B3 --> B4["Live Waveform + Real-time Speech Transcription"]
        B4 --> B5["Read Teleprompter & Step through Questions [ < ] [ > ]"]
        B5 --> B6["Tap [Photo] on Thumb Zone -> Binds Image to Timestamp"]
        B6 --> B7["Pause Recording -> Auto-deposits into audio_library.cluster"]
        B7 --> B8["Top Banner Alerts Missing Checklist Items"]
    end

    subgraph Flow2B["Flow B-2: Dedicated Camera & Video Bank"]
        C1["Open Photography / Video Bank (Q1)"] --> C2["Viewfinder with 3x3 Grid & Framing Guides"]
        C2 --> C3["Review Framing Suggestions (e.g. Raking light on loom reed)"]
        C3 --> C4["Select Checklist Item to Attach (e.g. 'Warp Reed Cross-Section')"]
        C4 --> C5["Tap Shutter (Photo or Hold for Video)"]
        C5 --> C6["Image auto-tagged & deposited into image_gallery.cluster"]
        C6 --> C7["Checklist updates -> Gallery reflects new media"]
    end

    subgraph Flow3["Flow C: Evening Triage & Synthesis"]
        D1["Open Triage / File Directory (Q3 + Q4)"]
        D2["Review audio_library.cluster (Listen bookmarks, edit transcript)"]
        D3["Review image_gallery.cluster (Checklist tags & captions)"]
        D4["Input Quantitative Data into Spreadsheet Blocks"]
        D5["One-Tap Export: Compile to Unified Research Dossier (PDF/DOC)"]
    end

    Flow1 --> Flow2A
    Flow1 --> Flow2B
    Flow2A --> Flow3
    Flow2B --> Flow3
```

---

## 2. Automated Database Deposition Architecture

To ensure zero file clutter and immediate organization, all data captured in the field is deposited automatically into structured files/directories under the master project database:

```
┌────────────────────────────────────────────────────────────────────────┐
│ MASTER PROJECT DATABASE: [Project_Name] (e.g., "Pochampally Ikat")     │
├────────────────────────────────────────────────────────────────────────┤
│ ├── 📷 image_gallery.ikat                                              │
│ │   ├── [All photos & videos tagged by craft stage, tool, & informant] │
│ │   └── [Bound to visual checklist IDs & audio timestamps]             │
│ │                                                                      │
│ ├── 🎙️ audio_library.ikat                                              │
│ │   ├── [Raw high-fidelity audio recordings (.m4a/.wav)]               │
│ │   ├── [Dynamic waveforms & timestamped bookmarks]                    │
│ │   └── [Live transcription logs with dialect tags]                    │
│ │                                                                      │
│ ├── 📝 notes_archive.ikat                                              │
│ │   ├── [Questionnaires & checklists fed into HUD]                     │
│ │   ├── [Daily evening journals & ethnographic observations]           │
│ │   └── [Quantitative metric logs & Excel data tables]                 │
│ │                                                                      │
│ └── 📁 files_directory.ikat                                            │
│     ├── [Preloaded secondary reference PDFs, GI registries, monographs]│
│     └── [Final compiled research dossiers (PDF/DOC/Markdown)]          │
└────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Low-Fidelity Screen Layouts & Structural Wireframes

### Screen 1: Project & Cluster Database Selector

```
┌────────────────────────────────────────────────────────┐
│ [👤 Profile / Info]                     [⚙️ Settings] │
│                                                        │
│  FIELDSCRIBE ARCHIVE                                   │
│  Select Research Project / Cluster Database            │
│                                                        │
│  ┌──────────────────────────────────────────────────┐  │
│  │ 📁 Pochampally Ikat Cluster 2026                 │  │
│  │    12 Audio Sessions • 84 Photos • 4 Datasets    │  │
│  └──────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────┐  │
│  │ 📁 Cheriyal Scroll Painting Documentation       │  │
│  │    6 Audio Sessions • 140 Photos • 2 Questionn.  │  │
│  └──────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────┐  │
│  │ 📁 Natural Dye Botany & Chemistry (Secondary)   │  │
│  │    3 Reference PDFs • 2 Spreadsheets             │  │
│  └──────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────┐  │
│  │ [ + Create New Project Database ]                │  │
│  └──────────────────────────────────────────────────┘  │
│                                                        │
└────────────────────────────────────────────────────────┘
```

---

### Screen 2: Project Command Hub (The 4 Quadrants)

```
┌────────────────────────────────────────────────────────┐
│  ◄ [Projects]   POCHAMPALLY IKAT CLUSTER       [Sync]  │
├───────────────────────────┬────────────────────────────┤
│                           │                            │
│  📷 PHOTOGRAPHY &         │  🎙️ AUDIO LIBRARY &        │
│     VIDEO BANK            │     TELEPROMPTER HUD       │
│                           │                            │
│  • Viewfinder & Framing   │  • Live Transcription      │
│  • Visual Shot Checklist  │  • Spoken Teleprompter     │
│  • Media Gallery & Tags   │  • Audio Trimmer & Editor  │
│                           │                            │
├───────────────────────────┼────────────────────────────┤
│                           │                            │
│  📁 SAMPLES & FILE        │  📝 NOTES, QUESTIONNAIRES  │
│     DIRECTORY (TRIAGE)    │     & DOC SYNTHESIS        │
│                           │                            │
│  • Preloaded Reference    │  • Rich Docs & PDF Builder │
│    PDFs & Literature      │  • Question & Shot Creator │
│  • Primary Data Archive   │  • Spreadsheet / Tallies   │
│  • Final Dossier Exports  │  • Transcript Repository   │
│                           │                            │
├───────────────────────────┴────────────────────────────┤
│           ( • )         (   )         (   )         (   )          │  ◄── 4-Quadrant Module Dots
└────────────────────────────────────────────────────────┘
```

---

### Screen States & Edge-Case Architecture

#### 1. Audio HUD States
* **Active Recording State:** Dynamic waveform in motion, continuous speech-to-text scrolling in real-time, `[❚❚ PAUSE]` active in center thumb zone.
* **Paused State (Option A):** Waveform freezes. Top non-intrusive banner slides down showing missing checklist items (e.g., *"Missing: 1 macro photo, wage calculation"*). Center button displays `[▶ RESUME]`.
* **Save State (Option B):** Tapping top `[Save]` triggers a modal sheet: *"Save Session to audio_library.cluster & Proceed to Evening Triage"* or *"Keep Editing / Resume"*.
* **Noise Edge Case (`[NOISE - f]`):** When ambient loom racket exceeds voice threshold, the top indicator glows warning amber (`#FFB800`), prompting repositioning.

#### 2. Camera & Video Bank States
* **Live Viewfinder:** 3x3 grid guidelines, top dynamic framing suggestions based on craft lighting.
* **Checklist Selector Drawer:** Pull-up list of unshot visual prompts to tag the photo/video before or on snap.
* **Shutter & Deposit Behavior:** Snapping a photo/video gives a tactile shutter pulse; the captured thumbnail animates and deposits into the corner gallery icon (native smartphone camera mental model). The linked checklist prompt receives an immediate completion tag.

---

### Screen 2-B: Photography & Video Bank (Framing & Checklist View)

```
┌────────────────────────────────────────────────────────┐
│  [⚡ Flash]   [📐 Grid: 3x3]   [🔍 Macro]   [⚙️ Guide]  │
├────────────────────────────────────────────────────────┤
│  ┌──────────────────────────────────────────────────┐  │
│  │ 💡 Framing Suggestion:                           │  │
│  │ "Keep the reed teeth aligned with upper third;   │  │
│  │  ensure natural raking light highlights texture."│  │
│  └──────────────────────────────────────────────────┘  │
│                                                        │
│       ┌─────────┬─────────┬─────────┐                  │
│       │         │         │         │                  │
│       ├─────────┼─────────┼─────────┤  ◄── 3x3 Grid    │
│       │         │    +    │         │      Framing HUD │
│       ├─────────┼─────────┼─────────┤                  │
│       │         │         │         │                  │
│       └─────────┴─────────┴─────────┘                  │
│                                                        │
│  [📌 Attach to Checklist: [▼ Warp Reed Cross-Section] ]│
├────────────────────────────────────────────────────────┤
│  [🖼️ Gallery]             [ ⚪ SHUTTER ]            [🔄 Flip]│
└────────────────────────────────────────────────────────┘
```

---

### Screen 3: File Directory & Preloaded Reference Archive

```
┌────────────────────────────────────────────────────────┐
│  ◄ [Hub]       SAMPLES & FILE DIRECTORY        [+ Upload]│
├────────────────────────────────────────────────────────┤
│  [All Files]   [Preloaded PDFs]   [Data Sheets]   [Dossiers]│
├────────────────────────────────────────────────────────┤
│  PRELOADED SECONDARY RESEARCH (IMPROVE QUALITY)        │
│  ┌──────────────────────────────────────────────────┐  │
│  │ 📄 Pochampally_Geographical_Indication_Spec.pdf   │  │
│  │    Govt GI Registry • 4.2 MB • Pre-Field Ref     │  │
│  └──────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────┐  │
│  │ 📄 Historical_Telangana_Weaving_Monograph.pdf    │  │
│  │    Archival Literature • 18.5 MB • Academic Ref  │  │
│  └──────────────────────────────────────────────────┘  │
│                                                        │
│  PRIMARY FIELDWORK ARCHIVES                            │
│  ┌──────────────────────────────────────────────────┐  │
│  │ 📊 Yarn_Count_Cost_Calculations.xlsx             │  │
│  │    Quantitative Sheet • 14 Entries • Today 11:20 │  │
│  └──────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────┐  │
│  │ 📑 Ramulu_Master_Interview_Dossier.md            │  │
│  │    Compiled Case Study • Audio + Photos Linked   │  │
│  └──────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────┘
```

---

### Screen 4: Notes, Questionnaires & Quantitative Studio Workspace

```
┌────────────────────────────────────────────────────────┐
│  ◄ [Hub]       NOTES & RESEARCH STUDIO         [Export]│
├────────────────────────────────────────────────────────┤
│  Document: Master Weaver Ramulu — Field Dossier        │
│  Linked Database: Pochampally Ikat Day 01              │
├────────────────────────────────────────────────────────┤
│  [  JOURNAL / TEXT NOTES  ]   [★ DATA / SPREADSHEET ★] │  ◄── Tabbed Switcher (Option B)
├────────────────────────────────────────────────────────┤
│  INQUIRY PROMPT BUILDER & HUD TOGGLES:                 │
│  [🎙️] How many days does the tie-dye binding take?     │  ◄── Inline HUD Toggles (Option A)
│  [📷] Macro cross-section of reed & warp threads       │
│                                                        │
│  JOURNAL / OBSERVATIONAL LOG:                          │
│  > "Loom room has natural north lighting. The rhythm   │
│  > of the flying shuttle is approximately 60 beats/min."│
│                                                        │
│  TAB 2: DATA & SPREADSHEET (Active when switched):     │
│  ┌───────────────────────┬────────────┬─────────────┐  │
│  │ Metric Parameter      │ Field Data │ Benchmark   │  │
│  ├───────────────────────┼────────────┼─────────────┤  │
│  │ Reed Count (Gauge)    │ 84 ends/in │ 80-100 ends │  │
│  │ Raw Silk Cost         │ ₹4,800/kg  │ ₹4,500 avg  │  │
│  │ Saree Weaving Hours   │ 42 Hours   │ 40-50 Hours │  │
│  │ Daily Artisan Wage    │ ₹450       │ ₹350 State  │  │
│  └───────────────────────┴────────────┴─────────────┘  │
└────────────────────────────────────────────────────────┘
```

---

### 3. Unified Dossier Export Architecture

When tapping `[Export Dossier]` from the Notes Studio or File Directory, the system compiles all interconnected data into an academic case study (Markdown / PDF):

1. **Artisan Bio & Profile Card:** Name, craft lineage, location, age, generational history, cluster context.
2. **Key Quotes & Vernacular Transcripts:** Verbatim spoken quotes linked with audio timestamp chips and vernacular Telugu/Hindi terms.
3. **Embedded Visual Gallery:** High-resolution photos and technique clips tagged by craft stage with field captions.
4. **Empirical Quantitative Data Table:** Saree dimensions, production hours, raw material cost breakdown, wage metrics.
5. **Field Notes & Ambient Observations:** Unsaid observations, spatial layout, lighting, workshop atmosphere, and ethnographic reflections.
