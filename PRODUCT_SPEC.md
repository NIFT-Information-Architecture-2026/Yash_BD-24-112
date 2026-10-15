# Product Specification: Dual-Track Field Research & Documentation Companion

> **Product Working Title:** *FieldScribe / Ethnix (Exploratory Research Companion)*  
> **Creative Director & Product Lead:** Yash (Fashion Communication, NIFT Hyderabad)  
> **Technical Project Architect:** AI Collaborator  
> **Current Lifecycle Stage:** Phase 1 (Product Specification & System Architecture)

---

## 1. Product Overview & System Architecture

The **Dual-Track Field Research Companion** is a standalone, mobile-first documentation and synthesis workspace built for design students, cultural researchers, and ethnographers working in craft clusters, field studies, and studio environments.

It bridges the gap between **qualitative narrative immersion** (stories, voice memos, craft processes, ambient details, photos) and **quantitative empirical rigor** (measurements, production times, costs, demographic tallies) without adding cognitive friction during live field interactions.

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                                SYSTEM ARCHITECTURE                                     │
├──────────────────────────┬──────────────────────────┬──────────────────────────────────┤
│ 1. LIVE CAPTURE ENGINE   │ 2. CONTEXT & TAXONOMY    │ 3. EMPIRICAL METRIC ENGINE       │
│ • Timestamped voice memos│ • Subject & Cluster tags │ • Numeric rapid-keypad inputs    │
│ • Multi-angle photo logs │ • Spatial & Room context │ • Dimension & gauge loggers      │
│ • Fast verbatim quotes   │ • Non-verbal cues / Mood │ • Production cost / time-motion  │
├──────────────────────────┴──────────────────────────┴──────────────────────────────────┤
│                              4. SYNTHESIS & DOSSIER ENGINE                             │
│ • Unified timeline auto-linking audio + photos + metrics                               │
│ • Cross-case comparative matrix & pattern detection                                   │
│ • One-tap compilation to structured Markdown / PDF Research Dossier                    │
└────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Core Functional Modules

### Module A: Active Field Session & Context Scaffolding
* **Session Setup:** Name, cluster/field location, date, primary research theme.
* **Participant / Informant Card:** Informant name, craft lineage, role, demographic profile.
* **Ambient Chips:** Single-tap logging of environmental context (*e.g., High Glare, Loom Noise, Intense Rhythm, Relaxed Atmosphere*).

### Module B: Multi-Modal In-Field Capture
* **Voice & Oral History:** Background audio recorder with quick "Bookmark" taps to highlight memorable quotes with exact timestamps.
* **Visual Craft Process Log:** Photo capture that automatically inherits active session tags (*e.g., Stage: Warp Dyeing, Tool: Charkha*).
* **Direct Observations & Quotes:** Verbatim note-taking with distinction between *direct quotes* and *researcher reflections*.

### Module C: Empirical Quantitative Log
* **Measurement Tracker:** Dimensions, yarn count, weight, gauge with integrated unit converter.
* **Economic & Time Tracker:** Raw material cost, daily output, time spent per unit, retail price.
* **Survey & Tally Pad:** Fast increment counters for sample populations, demographic distribution.

### Module D: Synthesis & Dossier Generator
* **Timeline View:** Chronological narrative integrating audio clips, tagged photos, and notes.
* **Matrix / Comparative View:** Compare multiple artisans, craft stages, or clusters side-by-side.
* **Export Engine:** Compiles all session data into a standardized, publication-ready research dossier (Markdown / PDF).

---

## 3. Technical Constraints & Design Principles
* **100% Standalone & Offline-First:** Operates fully in remote rural craft clusters with zero internet dependency.
* **One-Handed Mobile Ergonomics:** Large touch targets and high-contrast UI suited for outdoor sunlight and active walking.
* **Non-Intrusive Capture:** Designed to preserve natural eye contact and rapport with interview subjects.
