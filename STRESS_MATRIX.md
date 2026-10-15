# Phase 2: Cognitive Load & Environmental Stress Matrix (`STRESS_MATRIX.md`)

> **Project Title:** *FieldScribe / Ethnix (Exploratory Research Companion)*  
> **Product Lead & Creative Director:** Yash (Fashion Communication, NIFT Hyderabad)  
> **Technical Project Architect:** AI Collaborator  
> **Source:** Direct synthesis from Creative Director Fieldwork Sketch & Inputs (Oct 2026)

---

## 1. Environmental Stress vs. UX Solution Matrix

Fieldwork environments in craft clusters and rural communities subject both researcher and hardware to intense physical and cognitive strains. The interface must actively shield the user from cognitive overload.

| Environmental Stressor | Real-World Failure State | Product Architecture & Ergonomic Solution |
| :--- | :--- | :--- |
| **Harsh Outdoor Glare & Direct Sunlight** | Faded typography, low-contrast pastel colors, invisible icons, missed taps. | **Glare-Proof High-Contrast UI:** Monochromatic / high-contrast OLED black-and-white mode with bold strokes (2px+), heavyweight grotesque typography, and zero low-contrast grey-on-grey text. |
| **Acoustic Noise (Looms, Street, Wind)** | Poor audio playback, disrupted speech recognition, missed audio clipping cues. | **Visual Waveform HUD + Noise Filter:** Dedicated top noise indicator/filter (`NOISE - f`) with real-time dynamic waveform showing capture vitality without needing headphones. |
| **One-Handed Mobility (Standing / Walking)** | User drops phone or cannot reach top corners while holding physical notes/tools. | **Bottom-Anchored Thumb Zone:** All critical active-field triggers (`Pause/Play`, `Timestamped Photo`, `Timestamped Note`) concentrated within the bottom 25% of the screen. |
| **Rapport & Eye-Contact Etiquette** | Mid-interview popups and notifications interrupt conversation and disrespect the artisan. | **Silent In-Session Capture + Post-Interview Notification Banner:** Zero modal interruptions during active recording; non-intrusive summary banner surfaces at the top *only after* recording is paused/concluded. |

---

## 2. In-Field Heads-Up Display (HUD) Interface Architecture

Based on the Creative Director's architectural sketch, the live field screen is partitioned into three functional tiers:

```
┌────────────────────────────────────────────────────────┐
│  [ NOISE - f ]                  [ Session: Pochampally ]│  ◄── Top Status & Noise Control
├────────────────────────────────────────────────────────┤
│                                                        │
│             /\    /\      /\        /\                 │
│  ──────────/  \──/  \────/  \──────/  \──────────────  │  ◄── Audio Waveform & Live Transcription
│            Live Transcribed Spoken Dialogue...         │
│                                                        │
├────────────────────────────────────────────────────────┤
│  ◄ [Prev Q]       "What natural mordants do     [Next] ►│  ◄── Question & Photo Prompt Panel
│                    you use for red dye?"               │      (Contextual inquiry slider)
├────────────────────────────────────────────────────────┤
│  ////////////////// THUMB ZONE ////////////////////////│
│                                                        │
│    ( 📝 Note )         [ ❚❚ PAUSE / PLAY ]     ( 📷 Photo )  │  ◄── Primary Tactical Triggers
│    + Timestamp             (Master Toggle)     + Timestamp│      (One-handed thumb reach)
└────────────────────────────────────────────────────────┘
```

### Breakdown of the 3 Screen Zones:
1. **Upper Zone (Sensory Feedback & Live Transcription):**
   * Real-time audio waveform giving immediate visual confidence that the voice is recording clearly amidst ambient loom racket.
   * **Continuous Live Hands-Free Transcription:** The system transcribes spoken dialogue in real-time in the background without requiring any typing. The researcher keeps their hands free while reading prompts.
2. **Middle Zone (Contextual Inquiry Slider):**
   * Prompts the current question/checklist item (`xyz ... ?`).
   * Clean `[Previous Question]` and `[Next Question]` arrows allowing rapid pacing without obscuring the audio monitor.
3. **Lower Zone (The Tactical Thumb Zone):**
   * **Left Trigger:** `Notes with Timestamp` — Instantly anchors key audio timestamps and spoken moments for post-interview review without manual text entry.
   * **Center Master Trigger:** `Pause / Play` — Prominent, oversized tactile button to control the audio stream.
   * **Right Trigger:** `Clip a Photo with Timestamp` — Instant camera trigger that binds the shot directly to the exact second in the interview.

---

## 3. The "Post-Interview" Triage & Smart Photo Recommendation Banner

To resolve **Checklist Anxiety** and ensure complete visual documentation without interrupting live dialogue:

* **During Active Recording (Constant Background Scan):** The system continuously scans dialogue and session state silently. No intrusive warnings or modal interruptions.
* **On Pause / Stop Trigger (Smart Post-Interview Recommendations):** A clean, high-visibility notification bar slides in at the top of the screen:
  > **Session Checklist & Photo Guidance:**
  > *"Interview paused. 3 of 4 core prompts covered.*
  > *💡 **Visual Recommendation:** During discussion on 'Warp Sizing' at 04:15, no close-up was logged. Take a focused macro photo of the reed and starch trough before concluding."*
* This guarantees the researcher never leaves a cluster without essential high-quality imagery, while keeping their active attention 100% focused on human rapport during the conversation.
