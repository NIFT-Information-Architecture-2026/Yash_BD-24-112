# Phase 3: Information Architecture & Taxonomy Specification (`IA_SPEC.md`)

> **Project Title:** *FieldScribe / Ethnix (Exploratory Research Companion)*  
> **Product Lead & Creative Director:** Yash (Fashion Communication, NIFT Hyderabad)  
> **Technical Project Architect:** AI Collaborator  
> **Source:** Direct translation of Creative Director Wireframe Dossier (Pages 1–5, Oct 2026)  
> **Lifecycle Stage:** Phase 3 — Information Architecture & Taxonomy

---

## 1. Global Sitemap & Navigation Flow

The system operates on an interconnected **Hub-and-Spoke Architecture**: a central project selector leads into a 4-quadrant command center, which orchestrates live capture, questionnaires, notes, and file synthesis.

```mermaid
flowchart TD
    S1["Screen 1: Project Database (Clusters / Projects)"] --> S2["Screen 2: Project Command Hub (4 Quadrants)"]
    
    S2 --> Q1["Quadrant 1: Photography / Video Bank"]
    S2 --> Q2["Quadrant 2: Audio Library & Teleprompter"]
    S2 --> Q3["Quadrant 3: Samples & File Directory (Triage)"]
    S2 --> Q4["Quadrant 4: Notes & Research Questionnaire Library"]

    Q4 -.->|"Loads Questionnaires & Checklists into"| Q2
    Q4 -.->|"Loads Shot Lists into"| Q1
    Q2 -.->|"Pushes Live Transcripts & Bookmarks into"| Q4
    Q1 -.->|"Pushes Tagged Media into"| Q3
    Q3 -.->|"Feeds Synthesis & Doc Export"| Q4
```

---

## 2. Screen-by-Screen Structural Hierarchy

### Screen 1: Project & Cluster Database Selector
* **Header:** `User Profile / Info` (Left), `Settings` (Right).
* **Body:** Vertical stack of project containers / folders (e.g., *Pochampally Ikat Cluster 2026*, *Cheriyal Scroll Painting 2026*, *Kalamkari Natural Dyes*).
* **Interaction:** Tapping a project opens its specific 4-quadrant workspace.

### Screen 2: Project Command Hub (The 4 Quadrants)
* **Header:** Active `Project Name` with breadcrumb back to Screen 1.
* **4 Primary Action Quadrants:**
  1. **Top-Left: Photography / Video Bank** (Capture viewfinder, visual checklist, framing guides, sample gallery).
  2. **Top-Right: Audio Library & HUD** (Live recording, waveform monitor, question teleprompter, audio database).
  3. **Bottom-Left: Samples & File Directory / Data Archive** (Document storage, raw spreadsheets, empirical data, cluster census).
  4. **Bottom-Right: Notes & Questionnaire Library** (Document creation: Doc/PDF/Excel, interview question builder, evening journal, transcription archive).
* **Footer:** 4-dot quick indicator for switching modules.

### Screen 2-A: Live Audio & Teleprompter HUD (In-Field Mode)
* **Top Bar:** Audio Session Title, `Save` button, `Noise Filter / Frequency Indicator`.
* **Upper Zone:** Dynamic Audio Waveform + Live Continuous Speech Transcription.
* **Middle Zone:** **Teleprompter for Questions** (scrollable/steppable prompt cards loaded directly from the Notes App).
* **Bottom Thumb Zone:**
  * Left: `[Notes]` (Timestamped memo trigger).
  * Center: `[Recording On / Off]` (Master tactile control).
  * Right: `[Pictures]` (Instant photo capture bound to current timestamp & question).

### Screen 2-B: Camera & Sample Capture Interface
* **Framing HUD:** 3×3 Rule-of-Thirds Grid, lighting/exposure guide, macro indicator.
* **Smart Checklist Notification:** Banner prompting uncaptured shots (e.g., *"Macro tool shot pending"*).
* **Bottom Bar:** Settings, Shutter Button, Quick Gallery thumbnail.

### Screen 3: Evening Triage (Files + Notes Directory)
* Split-pane or unified list combining recorded audio tracks, linked photographs, raw notes, and empirical sheets.
* Review transcriptions, adjust vernacular translations, and verify checklist completion.

---

## 3. Relational Content Taxonomy (Answers Page 4 & 5)

Yes, your handwritten outline on Pages 4 & 5 is the **definition of an Entity Relationship Taxonomy**. Everything in the database is bi-directionally interconnected:

```
┌────────────────────────────────────────────────────────────────────────┐
│                      PROJECT / CLUSTER ROOT                            │
└──────────────────────────────────┬─────────────────────────────────────┘
                                   │
      ┌────────────────────────────┼───────────────────────────┐
      ▼                            ▼                           ▼
[ 1. AUDIO ENTITY ]      [ 2. PHOTO/VIDEO ENTITY ]   [ 3. NOTES & DOC ENTITY ]
• Audio file (.m4a/.wav) • High-res image / clip     • Structured Questionnaires
• Live transcript text   • Framing & grid settings   • Rich text field journals
• Timestamped bookmarks  • Checklist tag (e.g. Macro)• Quantitative spreadsheets
• Linked Question ID     • Bound to Audio timestamp  • Final export (PDF/DOC/XLS)
      │                            │                           │
      └────────────────────────────┼───────────────────────────┘
                                   ▼
                   [ 4. INTERCONNECTED SYNTHESIS ]
       • Question in Notes -> Drives Teleprompter in Audio
       • Audio Recording   -> Feeds Transcripts back to Notes
       • Camera Snap       -> Stamps into Audio Timeline & File Dir
```

---

## 4. Technical Feasibility: Vernacular Indian Language Audio Transcription

Accurately transcribing spoken Indian languages (Telugu, Hindi, Tamil, Kannada, Marathi, Bengali, etc.)—especially in regional dialects and noisy outdoor environments—is accomplished through a **Hybrid Dual-Engine Architecture**:

```
                       AUDIO CAPTURE STREAM
                                │
        ┌───────────────────────┴───────────────────────┐
        ▼                                               ▼
[ OFFLINE / LOW-CONNECTIVITY ]             [ ONLINE / POST-FIELD SYNC ]
• Lightweight On-Device Engine             • High-Accuracy Indic Speech Engine
• Web Speech API / On-Device Whisper.cpp   • Bhashini API (Govt of India Indic AI)
• Phonetic live draft on teleprompter      • or AI4Bharat / IndicWhisper model
• Zero data loss in rural clusters         • Flawless dialect vocabulary & grammar
```

1. **In the Field (Offline-First):**
   * Uses browser/device speech recognition or quantized local models (such as `Whisper.cpp` / WebAssembly) running directly on the phone hardware with zero internet required.
   * Produces an immediate, live scrolling phonetic transcript in the HUD teleprompter so the researcher can monitor what was said.
2. **Post-Field / Evening Triage (High-Fidelity AI Sync):**
   * When reconnected to campus/hotel Wi-Fi, the raw audio file syncs to state-of-the-art Indic models:
     * **Bhashini:** Open-source platform by MeitY (Government of India) specifically trained on 22 official Indian languages and regional dialects.
     * **AI4Bharat IndicWhisper:** Top-tier benchmark for Indian accented English and regional language speech-to-text.
   * Transcripts automatically update with accurate vernacular terminology, craft jargon, and English translation side-by-side.
