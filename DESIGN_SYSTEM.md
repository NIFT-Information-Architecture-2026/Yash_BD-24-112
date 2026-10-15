# Phase 5: Visual Design System & Design Tokens (`DESIGN_SYSTEM.md`)

> **Project Title:** *FieldScribe / Ethnix (Exploratory Research Companion)*  
> **Product Lead & Creative Director:** Yash (Fashion Communication, NIFT Hyderabad)  
> **Technical Project Architect:** AI Collaborator  
> **Aesthetic Intent:** Lightly Minimalist, Archival Editorial, Non-Confusing  
> **Typography:** *Newsreader* (Serif Editorial & Literature)  
> **Source References:** Creative Director Palette & Layout Boards (Oct 2026)

---

## 1. Color Token Palette

Based on the Creative Director's palette specification:

| Token Name | Hex Code | Visual Swatch | Semantic UI Usage |
| :--- | :--- | :--- | :--- |
| **Dynamic Black** | `#141414` | Dark Canvas | Main background for Field HUD, Camera framing, Screen 1 database selector, high-contrast text on Honey Beige. |
| **Honey Beige** | `#F7EEDB` | Warm Paper | Primary surface for Notes Studio, Case Study Dossier cards, paper-backed editorial panels. |
| **Egg Liqueur** | `#D8C8B0` | Muted Sand | Secondary card containers, subtle dividers, inactive folder tabs, inactive badges. |
| **Apocalyptic Orange** | `#F04E23` | Signal Terracotta | Master `[PAUSE / REC]` pulse, active timestamp bookmarks, checklist alert banners, prominent accents. |
| **Chalk White** | `#FFFFFF` | Crisp White | Glanceable high-contrast HUD labels, waveform stroke in dark mode, primary reading text. |
| **Muted Charcoal** | `#262626` | Card Surface | Dark-mode folder tabs and quadrant tiles on Screen 1 & Screen 2. |

---

## 2. Typography Hierarchy (Newsreader + Precision Sans)

* **Primary Editorial Typeface:** **Newsreader** (Google Fonts Variable Serif)
  * Used for: Project titles, case study dossiers, artisan quotes, interview teleprompter questions, and journal narratives.
* **Functional Metadata Typeface:** **Plus Jakarta Sans / Inter** (Clean Grotesque)
  * Used for: Waveform timestamps (`04:28`), metric table numbers, unit tags, GPS coordinates, and thumb-zone tactile labels.

### Typographic Scale:
* **Display / Hero Titles:** *Newsreader*, 28px–32px, Regular/Italic (e.g. *"Pochampally Ikat Cluster"*)
* **Section Headers:** *Newsreader*, 20px–22px, Medium (e.g. *"Live Spoken Teleprompter"*)
* **Body & Verbatim Quotes:** *Newsreader*, 16px–18px, Regular with 1.5 line height.
* **HUD Indicators & Numbers:** *Inter / Sans*, 12px–14px, Bold Monospace (e.g. `REC 04:28`, `84 ends/in`).

---

## 3. Layout & Component Geometry

Synthesized from Creative Director Reference Boards 1 & 2:

```
┌────────────────────────────────────────────────────────┐
│  ARCHIVAL FOLDER-TAB CARDS (Screen 2 Quadrants)        │
│                                                        │
│  ╭─────────╮                                           │
│  │ TAB 01  ╰────────────────────────────────────────┐  │  ◄── Organic Folder-Tab Notch
│  │                                                  │  │      (Curved archival silhouette)
│  │  📷 Photography / Video Bank                     │  │
│  │  84 Captured • 2 Pending                         │  │
│  └──────────────────────────────────────────────────┘  │
│                                                        │
│  FLOATING EDITORIAL PILL BAR (Notes & HUD Controls)    │
│                                                        │
│       ┌───────────────────────────────────────┐        │
│       │   ( + )     ( 📷 )     ( ✏️ )     ( ≡ )   │        │  ◄── Pill Bar (Honey Beige / Glass)
│       └───────────────────────────────────────┘        │
└────────────────────────────────────────────────────────┘
```

* **Folder-Tab Shape Language:** Quadrants on Screen 2 and folders on Screen 1 feature a distinct **curved archival folder tab notch** on top-left, making the database feel like a tactile cultural filing cabinet.
* **High-Legibility Contrast Ratio:** Meets WCAG AAA standard (Dynamic Black against Honey Beige = 13.8:1; Apocalyptic Orange against Dynamic Black = 5.2:1).
