# Phase 1: Narrative, Objectives & UX Research Dossier

> **Project Title:** *FieldScribe / Ethnix: The Dual-Track Fieldwork & Ethnography Companion*  
> **Product Lead & Creative Director:** Yash (Fashion Communication, NIFT Hyderabad)  
> **Role:** Technical Project Architect & UX Method Mentor  
> **Lifecycle Stage:** Phase 1 — Narrative & Objectives (Completed & Synthesized)

---

## 1. Executive Vision & Problem Statement

Fieldwork in cultural studies, craft documentation, ethnography, and design research is an inherently chaotic, multi-sensory process. Researchers constantly navigate between the **poetic, human, and intangible** (oral stories, unspoken tensions, body language, artisanal techniques, archival textures) and the **empirical, structural, and numeric** (production measurements, price breakdown, demographic counts, time studies, survey tallies).

### The Core Pain Points
1. **The Multi-Source Fragmentation Crisis:** Researchers record audio on their phone, jot quick notes in a physical diary, snap 400 unlabeled craft photos, and scribble price tallies in loose margins. Connecting photo #247 to artisan quote #12 days later during synthesis is exhausting and prone to data loss.
2. **The "Unsaid & Ambient" Blindspot:** Fleeting, tacit observations (spatial layout, ambient room sound, body gestures, light conditions, emotional atmosphere) are rarely captured in standard survey tools.
3. **Translation & Transcription Bottleneck:** Regional dialect interviews are hard to transcribe and translate while maintaining authentic local idioms.
4. **The Synthesis & Comprehension Mountain:** Transforming 50 hours of scattered field data into structured case studies, comparative tables, and pattern discoveries without burning out.
5. **Indoor-to-Outdoor Environmental Shift:** The tool must be resilient for high-mobility, noisy outdoor craft clusters (one-handed capture, offline-first) while offering deep analytical layout for indoor desk synthesis.

---

## 2. Dual-Track Fieldwork Taxonomy Matrix

```
                          THE DUAL-TRACK DATA TAXONOMY
                                       │
            ┌──────────────────────────┴──────────────────────────┐
            ▼                                                     ▼
  [ QUALITATIVE SPHERE ]                                [ QUANTITATIVE SPHERE ]
  • Oral stories & life accounts                        • Metric measurements (dimensions, gauge)
  • Master-artisan quotes & vernacular terms            • Unit prices, raw material & production costs
  • Step-by-step craft technique logs                   • Demographic variables (age, lineage, gender)
  • Tactile/texture & material descriptions             • Sample counts & survey tallies
  • Archival references & journal excerpts              • Time-motion studies (hours per unit)
  • "Unsaid details" (gestures, mood, space)            • Quantified qualitative tags (frequency/effort)
```

| Domain | Data Entities Captured | Primary Capture Mode | Field UX Requirement |
| :--- | :--- | :--- | :--- |
| **Oral History & Human Voice** | Life stories, folklore, artisan quotes, regional terminology, spoken accounts. | Quick Audio Recorder with timestamped bookmarking & translation notes. | Single-tap voice bookmarking without interrupting eye contact. |
| **Visual & Material Anatomy** | Step-by-step technique stages, tool anatomy, material textures, macro details, archival scans. | Multi-modal Camera Log with immediate tag-on-snap (Subject, Stage, Material). | Bulk tagging on snap so photos aren't orphaned in the camera roll. |
| **Empirical & Economic Data** | Dimensions, fabric thread counts, daily output, wage splits, material prices, tool dimensions. | Structured Numeric Micro-Forms & Quick Counter/Calculator Widgets. | Rapid numerical keypad inputs with built-in unit converters. |
| **Demographics & Cluster Census** | Artisan age, generations in craft, gender representation, household size, SHG affiliations. | Micro-Survey & Demographic Profiling Cards. | Reusable participant templates linked to all their respective media. |
| **Context & Spatial Ambience** | Weather, workshop lighting, olfactory notes, ambient noise level, spatial layout, emotional tone. | "Ambient / Unsaid" Sensor & Reflection Chips (Tags: High Tension, Calm, Natural Light). | Quick one-tap ambient chip selectors. |
| **Cross-Synthesis & Pattern Mining** | Cross-case comparisons, anomaly detection, recurring motif frequencies, thematic clusters. | Comparative Grid & Matrix Synthesis View. | Side-by-side card comparison and thematic aggregation. |

---

## 3. "How Might We" (HMW) Design Scaffolding

```mermaid
flowchart TD
    A[HMW Design Foundations] --> B[Capture in Chaos]
    A --> C[Preserve the Unsaid]
    A --> D[Synthesize Without Friction]
    A --> E[Bridge Qual + Quant]

    B --> B1["HMW make one-handed field capture instant in noisy craft clusters?"]
    C --> C1["HMW capture ambient atmosphere, body language, and subtle spatial cues?"]
    D --> D1["HMW auto-link photos, voice timestamps, and notes into instant case studies?"]
    E --> E1["HMW quantify qualitative patterns without stripping the human narrative?"]
```

1. **HMW Capture in Chaos:** *How might we enable a researcher to capture audio, photo, and numerical measurements simultaneously with zero interruption to their conversational flow?*
2. **HMW Preserve the Unsaid:** *How might we prompt and log non-verbal, spatial, and ambient observations that are normally forgotten after leaving the field?*
3. **HMW Connect the Dots (Synthesis):** *How might we automatically bind every photo, quote, and price tally to a specific participant and craft stage, eliminating the post-fieldwork sorting nightmare?*
4. **HMW Bridge Qual + Quant:** *How might we allow researchers to aggregate and compare qualitative observations (e.g., motif complexity) alongside quantitative metrics (e.g., time to weave, retail price) in real time?*

---

## 4. Context of Use & Environment Profiles

* **Outdoor / Field Cluster Mode (e.g., Rural Weaving Loom, Kiln, Street Market):**
  * High ambient glare, background noise, high physical mobility (standing, walking).
  * Needs high-contrast, large touch targets, offline data persistence, quick voice-to-note bookmarks.
* **Indoor / Studio & Desk Synthesis Mode (e.g., Design Studio, NIFT Resource Center, Archive):**
  * Deep focus, multi-window reference, comparative analysis.
  * Needs rich desktop/tablet layout, split-screen synthesis, cross-case matrices, and export to markdown/dossier.
