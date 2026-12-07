# FORGESIGHT HUD
## Welding Helmet with F-35-Style Heads-Up Display | Version 2.0
**ForgeFront Systems | Wake Industries**

**Project:** ForgeSight HUD — the ForgeSight verification brain, moved from a phone screen into the welder's visor  
**Origin:** ForgeSight v1.0 (CNC setup guardian — Meta Global AI Developer Hackathon, Oct–Nov 2026)  
**New direction:** December 6, 2026 — Justin Evans

---

## 1. The Idea

The F-35 pilot doesn't look down at a dashboard. The jet's data — speed, targeting, threats, the view *through* the airframe — is projected onto the inside of the helmet visor, right where the pilot is already looking.

A welder works the same way. Hands full, eyes locked on the puddle, head down in the hood. The information that matters — travel speed, torch angle, heat input, whether this bead is right — lives on a clipboard, a printout, or in the welder's head. By the time a defect is found, the weld is cold.

**ForgeSight HUD puts the verification inside the hood.** The welder sees the joint, the path, and the verdict in the visor, in real time, while the arc is live.

The v1.0 brain doesn't change: see, understand, compare, verify, document — every conclusion backed by evidence. What changes is where the operator meets it.

---

## 2. What the Welder Sees

Projected onto the visor, overlaid on the live weld:

| HUD Element | What It Shows |
|---|---|
| **Weld path line** | The joint line, highlighted — where the bead goes, where it ends |
| **Travel speed** | Live speed vs. target band; green in band, amber drifting, red out of spec |
| **Torch angle** | Work angle and travel angle vs. the WPS (welding procedure specification) |
| **Heat input** | Live amps/volts, computed heat input vs. the allowed window |
| **Bead profile** | Weld-pool width and shape vs. the required profile |
| **Defect flags** | Undercut, porosity risk, lack of fusion — flagged the instant the camera sees it |
| **Step / work order** | Current joint, pass number, what's next |
| **Verdict** | VERIFIED / REVIEW REQUIRED / MANUAL — same three statuses as v1.0 |

Everything is minimal and out of the center of vision. The puddle is always the hero. The HUD is a co-pilot, not a dashboard.

---

## 3. The F-35 Parallels (Deliberate)

| F-35 HMDS | ForgeSight HUD |
|---|---|
| Helmet-mounted display, data on the visor | Same — data on the welding visor |
| Distributed Aperture System — see through the airframe | Cameras see through arc glare; the welder sees the joint, not just the flash |
| Sensor fusion — one picture from many sensors | Visible + IR + weld-pool camera fused into one overlay |
| Look-to-aim — target follows the pilot's head | Joint tracking follows the welder's head and torch |
| Voice control — hands are busy flying | Voice control — hands are busy welding |
| Night vision built into the helmet | Low-light / dark-shop vision through the cameras |

---

## 4. Hardware

- **Auto-darkening filter (ADF), shade 5–13**, optical class 1 — the HUD sits behind the filter; when the arc strikes, the visor darkens and the display brightens to match. If the electronics die, the filter still darkens. **Fail-dark, always.**
- **Waveguide / micro-OLED display** — full-color overlay, readable in direct arc light.
- **Front cameras:** visible-light + IR weld-pool camera, shielded from spatter.
- **IMU head tracking** — the overlay stays locked to the joint as the welder moves.
- **Voice mic + bone-conduction audio** — commands and alerts without taking hands off the torch.
- **Battery pack** — belt-mounted, full-shift runtime, hot-swappable.
- **Shop link** — Wi-Fi / local mesh to the shop network; verification reports sync when the pass ends.
- **Shell** — ANSI Z87.1+ rated, standard hard-hat and respirator compatible.

---

## 5. Software (the v1.0 Brain, Re-Homed)

| Existing Asset | Contribution |
|---|---|
| Meta SAM 3.1 | Segments the joint, the bead, the puddle — in real time, frame by frame |
| Meta Muse Spark 1.3 | Reasons about the weld: is this bead within the WPS? Why not? What to change? |
| ForgeSight Verification System | VERIFIED / REVIEW REQUIRED / MANUAL — now rendered live in the visor |
| WAKE Industrial Core | Work orders, WPS library, inspection workflow |
| Titan / QRA / Sentinel | Evidence requirements, human approval, decision accountability |
| PRAXIS | Operator experience patterns — voice-first, glance-first |
| Athere Mesh | Shop-wide distribution, local processing |

**The rule that never changes: every conclusion must be supported by evidence.** A VERIFIED bead means the camera saw it, the model measured it, and the record kept the frames.

---

## 6. Build Phases

### Phase 0 | Concept & HUD Mock
- HUD layout mockups (what the welder sees, frame by frame).
- Weld-path overlay demo on recorded weld video.
- Hardware survey: ADF + waveguide options, camera modules, battery.
- **Standard:** The mockup is readable at a glance and the puddle stays the hero.

### Phase 1 | Bench Prototype
- Camera rig + display on a bench helmet; no live arc yet.
- SAM 3.1 segments joints and beads from recorded weld footage.
- Travel speed + angle computed from camera tracking.
- **Standard:** Joint and bead tracked correctly on real footage.

### Phase 2 | Live-Arc Prototype
- Full helmet, live welding. ADF + HUD under arc light.
- Real-time defect flags (undercut, porosity risk) with recorded evidence.
- Voice commands: "next pass", "mark defect", "show WPS".
- **Standard:** A deliberate defect is flagged live, with the frame that proves it.

### Phase 3 | Field Trials
- Real welders, real shop, real jobs. WPS compliance measured pass by pass.
- Verification reports generated per weld, per welder, per job.
- **Standard:** Three consecutive trial days with zero unsupported VERIFIED conclusions.

### Phase 4 | Production Path
- Hardened shell, certified optics, full-shift battery, shop deployment kit.
- **Standard:** A welder can put it on, strike an arc, and trust what it says.

---

## 7. Relationship to v1.0

v1.0 is not replaced. The CNC setup guardian remains the verification engine and the phone app remains a valid delivery surface — a setup check doesn't need a helmet. The HUD helmet is the second delivery surface, built on the same brain, aimed at the welder instead of the setup inspector. One brain, two helmets: the CNC guardian checks the setup, the welding helmet checks the weld.

The v1.0 roadmap (`docs/FORGESIGHT_MASTER_BUILD_ROADMAP_v1.0.md`) is preserved unchanged as the record of the original build.

---

## 8. Definition of Success

A welder strikes an arc, watches the HUD, finishes the pass, and the helmet tells them — with evidence — whether the weld is good. No clipboard. No rework discovered an hour later. No guessing.

**ForgeSight HUD: the F-35 helmet, for the shop floor.**

*ForgeSight HUD | ForgeFront Systems | Wake Industries*
*Version 2.0 | December 6, 2026*
