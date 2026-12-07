# FORGESIGHT — THE ASK AND THE SOLUTIONS
## Master Document | ForgeSight HUD Helmet + ForgeSight Robotics
**ForgeFront Systems | Wake Industries**

**Date:** December 6, 2026
**Directed by:** Justin Evans
**Repo:** justinevans4040-cloud/ForgeSight (private, main branch)
**Companion documents in the repo:**
- `docs/FORGESIGHT_MASTER_BUILD_ROADMAP_v1.0.md` — the original CNC setup guardian (preserved unchanged)
- `docs/FORGESIGHT_HUD_HELMET_v2.0.md` — the welding helmet with F-35-style heads-up display
- `docs/FORGESIGHT_ROBOTICS_LIGHTS_OUT.md` — the autonomous lights-out welding research project

---

# PART ONE — THE ASK

On December 6, 2026, Justin directed ForgeSight — previously a docs-only Meta Hackathon concept for a CNC setup guardian, low priority since October 2026 — to be reworked into a new product direction. The ask arrived as a series of directions across one working session. Nothing was removed from the original direction; every item below was added to it.

## Ask 1 — The welding helmet with an F-35-style heads-up display

"Start working on modifying ForgeSight in GitHub, to a welding helmet with heads-up display, fighter pilot style F-35."

ForgeSight becomes a welding helmet. The verification brain from v1.0 (see, understand, compare, verify, document — every conclusion backed by evidence) moves off the phone screen and into the welder's visor. The model is the F-35's helmet-mounted display system: the pilot doesn't look down at a dashboard; the data is projected onto the visor, right where the pilot is already looking. The welder works the same way — hands full, eyes on the puddle, head down in the hood.

## Ask 2 — Augmented reality: see through the part, optimal angle for blind welds

"Ability to use altered reality and make part or whatever see through and give optimal angle for perfect blind welds. If you can think of other options or abilities this needs add them."

Augmented reality (AR) that renders the hidden side of the workpiece in the visor, and an optimal-angle guide for blind welds — joints the welder cannot see directly (pipe joints, inside corners, overhead, tight assemblies). Justin also asked for any other abilities the product needs, added at Muse's judgment.

## Ask 3 — Haptics in the glove for optimal angles per weld type

"Haptics in the glove to indicate optimal angles per type of weld."

Vibration feedback in the welding glove, tuned to the optimal torch angle for each weld type and position, so the welder feels the correct angle instead of reading it.

## Ask 4 — OSHA rated for safety, lightweight advanced polymers

"Has to be OSHA rated for safety and light weight advanced polymers to accommodate the increased tech."

The helmet must carry real safety certification (OSHA), and the added technology must not make it heavy — advanced polymers must offset the weight of the HUD, cameras, and sensors.

## Ask 5 — Bluetooth camera pairing + robotics research project

"Bluetooth for camera pairing and begin a robotics research project for autonomous lights out operation. With an agentic inspector cataloging every weld and decision. Via Titan and Athere Mesh."

Two items in one direction:
- Bluetooth pairing for cameras (external cameras connecting to the helmet without cables).
- A new robotics research project: an autonomous lights-out welding cell — the shop runs unattended overnight — with a TITAN agentic inspector that catalogs every weld and every decision it makes, communicating via TITAN and Athere Mesh.

## Ask 6 — This document

"Create a detailed document explaining the ask and the solutions. Be detailed. Don't leave anything out."

This document. It records every ask above and every solution built in response, in full.

---

# PART TWO — THE SOLUTIONS

## 1. ForgeSight HUD — The Welding Helmet (v2.0)

**File:** `docs/FORGESIGHT_HUD_HELMET_v2.0.md` (pushed to GitHub, commit 77c5a8ea, then updated by commits d7a3401f, d32113c1, 71b3941e, 9127b455)

### 1.1 Product mission

The F-35 pilot doesn't look down at a dashboard. The jet's data — speed, targeting, threats, the view through the airframe — is projected onto the inside of the helmet visor, right where the pilot is already looking.

A welder works the same way. Hands full, eyes locked on the puddle, head down in the hood. The information that matters — travel speed, torch angle, heat input, whether this bead is right — lives on a clipboard, a printout, or in the welder's head. By the time a defect is found, the weld is cold.

ForgeSight HUD puts the verification inside the hood. The welder sees the joint, the path, and the verdict in the visor, in real time, while the arc is live.

The v1.0 brain doesn't change: see, understand, compare, verify, document — every conclusion backed by evidence. What changes is where the operator meets it.

### 1.2 What the welder sees in the visor

Projected onto the visor, overlaid on the live weld:

| HUD Element | What It Shows |
|---|---|
| Weld path line | The joint line, highlighted — where the bead goes, where it ends |
| Travel speed | Live speed vs. target band; green in band, amber drifting, red out of spec |
| Torch angle | Work angle and travel angle vs. the WPS (welding procedure specification) |
| Heat input | Live amps/volts, computed heat input vs. the allowed window |
| Bead profile | Weld-pool width and shape vs. the required profile |
| Defect flags | Undercut, porosity risk, lack of fusion — flagged the instant the camera sees it |
| See-through joint | The hidden side of the joint, rendered from the CAD model — see the root, the backside, and what's behind the part |
| Optimal-angle guide | A ghost torch showing the ideal angle and direction; your torch aligns to it |
| Step / work order | Current joint, pass number, what's next |
| Verdict | VERIFIED / REVIEW REQUIRED / MANUAL — same three statuses as v1.0 |

Everything is minimal and out of the center of vision. The puddle is always the hero. The HUD is a co-pilot, not a dashboard.

### 1.3 The F-35 parallels (deliberate)

| F-35 HMDS | ForgeSight HUD |
|---|---|
| Helmet-mounted display, data on the visor | Same — data on the welding visor |
| Distributed Aperture System — see through the airframe | Cameras see through arc glare; the welder sees the joint, not just the flash |
| Sensor fusion — one picture from many sensors | Visible + IR + weld-pool camera fused into one overlay |
| Look-to-aim — target follows the pilot's head | Joint tracking follows the welder's head and torch |
| Voice control — hands are busy flying | Voice control — hands are busy welding |
| Night vision built into the helmet | Low-light / dark-shop vision through the cameras |

### 1.4 Augmented reality: see-through and blind welds

This is the F-35's real trick, and it's the heart of the helmet.

**See through the part.** The helmet registers the workpiece against its CAD model and renders the hidden side of the joint in the visor — the root, the backside, the far wall of a pipe. The welder sees through the metal the way an F-35 pilot sees through the airframe. No guessing where the root is. No mirror, no second pair of eyes.

**Blind welds, made visible.** Pipe joints, inside corners, overhead, tight assemblies — anywhere the joint itself is out of direct sight. The HUD shows the joint line, the root gap, and the torch position relative to it, all from the CAD registration and head tracking. The welder follows the overlay, not line of sight.

**Optimal-angle guide.** A translucent "ghost torch" floats in the visor at the ideal work angle, travel angle, and stick-out for the current joint and WPS. The welder steers their real torch to match the ghost. Drift off the angle and the ghost turns amber, then red — corrected before the bead goes wrong, not after.

**Fit-up check before the arc.** Before striking, the helmet measures the real joint — root gap, bevel angle, misalignment — against the WPS and says GO or FIX IT. A bad fit-up caught in ten seconds saves a cut-out and a re-weld.

### 1.5 Additional capabilities (added at Muse's judgment, per Ask 2)

- **Thermal overlay** — live heat map of the joint: interpass temperature, cooling rate, heat-affected zone. Too hot to lay the next pass? The visor says so.
- **Weld-pool magnification** — pinch-zoom the puddle in the visor for fine TIG work without leaning in.
- **Multi-pass tracking** — which pass, which layer, what's done, what's left; interpass temp checked between every pass.
- **Post-pass scan** — the moment a pass ends, the helmet scans the bead profile against spec and flags rework immediately, while the welder is still in position.
- **Remote expert view** — a supervisor or inspector sees exactly what the welder sees, live, and can draw on the welder's visor ("grind here", "tie in there").
- **Record & playback** — every weld recorded with its HUD data, for training, certification evidence, and proving the weld was right.
- **Haptic nudge** — a subtle vibration when travel speed or angle drifts out of band; the welder corrects without ever looking away. (Superseded in detail by the glove haptics in §1.6.)
- **Air & fume warning** — particulate sensor in the helmet; alerts when fume levels rise and the respirator needs attention.
- **Process-aware shade** — ADF adapts automatically to MIG, TIG, or stick, and to amperage.
- **Offline mode** — the helmet works with no shop network; reports sync when it's back in range.
- **Digital twin sync** — every weld written back to the part's digital twin: as-built, with evidence, pass by pass.

### 1.6 Glove haptics — optimal angle by weld type

The visor shows the angle. The glove *feels* it.

Vibration motors in the welding glove give directional haptic cues while the welder works — no looking away, no reading numbers, just feel. Each weld type and position has its own optimal-angle profile, and the glove is tuned to it:

| Weld type / position | Optimal angle the glove holds you to |
|---|---|
| MIG, flat (1G/1F) | Push 10–15° travel, 90° work angle |
| MIG, vertical up (3G) | Push 5–10°, slight weave, watch the puddle |
| TIG, flat (1G) | Push 15–20° travel, 90° work, tight arc |
| TIG, pipe (5G/6G) | Angle follows the clock position — glove re-tunes as you walk the pipe |
| Stick, flat (1G) | Drag 15–30° travel, 90° work |
| Stick, overhead (4G) | Drag 10–15°, short arc, tight control |
| Overhead / out-of-position | Tighter tolerance band — smaller drift allowed before the glove speaks |

**How it feels:**
- **In band** — silent. The glove says nothing when the angle is right.
- **Drifting** — a soft pulse on the side to correct toward (thumb side = tilt forward, pinky side = tilt back).
- **Out of spec** — a firm double-buzz until the angle comes back.
- **Pattern, not noise** — short pulse = angle, long pulse = travel speed, so the welder knows which one to fix without looking.

The glove reads the torch angle live from the helmet cameras + IMU and compares it against the WPS profile for the joint being welded. Change the joint or the process and the glove re-tunes automatically — the welder never programs anything.

**Why gloves, not just the visor:** the visor is for information; the glove is for instinct. A welder's hands already know what right feels like — the haptics train that instinct and catch drift before the eye does. In a blind weld, where the visor overlay is doing the seeing, the glove is doing the steering.

### 1.7 Safety certification and weight

**OSHA rated, no exceptions.** The helmet is PPE first and a computer second.

- **OSHA 29 CFR 1910.252(b)(2)** — eye and face protection for welding, cutting, and brazing; **29 CFR 1910.133** — eye and face protection general requirements.
- **ANSI/ISEA Z87.1+** — impact-rated eye and face protection; the visor and ADF meet the high-impact (+) rating, optical class 1.
- **ANSI/ISEA Z89.1** — hard-hat compatible; the shell mounts to standard hard-hat suspensions.
- **Auto-darkening filter** — ANSI Z87.1 rated, shade 5–13, switching fast enough that the arc never reaches the eye unfiltered; **fail-dark** — if the electronics die, the filter still darkens.
- **Respirator compatible** — works with powered air-purifying respirators (PAPR) for fume-heavy work.
- **Certification path** — third-party tested and certified before any field trial; no uncertified helmet goes on a welder's head.

**Lightweight by design.** A standard auto-darkening hood runs about 1 lb (450–500 g). The HUD, cameras, and sensors add weight — the polymers take it back:

- **Carbon-fiber-reinforced shell** — same impact rating as steel-reinforced hoods at a fraction of the weight.
- **Advanced polymer frame** — glass-filled nylon and polycarbonate structure; the visor housing and camera mounts are molded, not machined.
- **Weight budget: under 2 lbs (900 g) on the head, total** — battery, the heaviest part, rides on the belt, not the helmet.
- **Balanced, not just light** — weight centered over the crown, not hanging off the front; a front-heavy hood causes neck fatigue by lunch.
- **All-day comfort** — padded, adjustable headgear; the welder forgets the tech is there.

The rule: the tech must never make the helmet heavier or less safe than the hood it's replacing.

### 1.8 Bluetooth camera pairing

External cameras pair to the helmet over Bluetooth, no cables: a second-angle shop camera, a borescope for inside pipe, a supervisor's tablet camera. Pair once, auto-connect after. The helmet fuses every paired feed into the same overlay.

### 1.9 Hardware stack

- **Auto-darkening filter (ADF), shade 5–13**, optical class 1 — the HUD sits behind the filter; when the arc strikes, the visor darkens and the display brightens to match. If the electronics die, the filter still darkens. Fail-dark, always.
- **Waveguide / micro-OLED display** — full-color overlay, readable in direct arc light.
- **Front cameras:** visible-light + IR weld-pool camera, shielded from spatter.
- **IMU head tracking** — the overlay stays locked to the joint as the welder moves.
- **Voice mic + bone-conduction audio** — commands and alerts without taking hands off the torch.
- **Bluetooth camera pairing** — external cameras pair wirelessly (see §1.8).
- **Haptic glove** — vibration motors in the welding glove, tuned per weld type and position (see §1.6). Belt-battery powered, same pack as the helmet.
- **Battery pack** — belt-mounted, full-shift runtime, hot-swappable.
- **Shop link** — Wi-Fi / local mesh to the shop network; verification reports sync when the pass ends.
- **Shell** — carbon-fiber-reinforced advanced polymer, ANSI Z87.1+ rated, hard-hat and respirator compatible (full spec in §1.7).

### 1.10 Software stack (the v1.0 brain, re-homed)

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

### 1.11 Helmet build phases

**Phase 0 | Concept & HUD Mock** — HUD layout mockups (what the welder sees, frame by frame); weld-path overlay demo on recorded weld video; hardware survey (ADF + waveguide options, camera modules, battery). Standard: the mockup is readable at a glance and the puddle stays the hero.

**Phase 1 | Bench Prototype** — Camera rig + display on a bench helmet; no live arc yet. SAM 3.1 segments joints and beads from recorded weld footage. Travel speed + angle computed from camera tracking. Standard: joint and bead tracked correctly on real footage.

**Phase 2 | Live-Arc Prototype** — Full helmet, live welding. ADF + HUD under arc light. Real-time defect flags (undercut, porosity risk) with recorded evidence. Voice commands: "next pass", "mark defect", "show WPS". Standard: a deliberate defect is flagged live, with the frame that proves it.

**Phase 3 | Field Trials** — Real welders, real shop, real jobs. WPS compliance measured pass by pass. Verification reports generated per weld, per welder, per job. Standard: three consecutive trial days with zero unsupported VERIFIED conclusions.

**Phase 4 | Production Path** — Hardened shell, certified optics, full-shift battery, shop deployment kit. Standard: a welder can put it on, strike an arc, and trust what it says.

### 1.12 Relationship to v1.0

v1.0 is not replaced. The CNC setup guardian remains the verification engine and the phone app remains a valid delivery surface — a setup check doesn't need a helmet. The HUD helmet is the second delivery surface, built on the same brain, aimed at the welder instead of the setup inspector. One brain, two helmets: the CNC guardian checks the setup, the welding helmet checks the weld.

The v1.0 roadmap (`docs/FORGESIGHT_MASTER_BUILD_ROADMAP_v1.0.md`) is preserved unchanged as the record of the original build.

### 1.13 Helmet definition of success

A welder strikes an arc, watches the HUD, finishes the pass, and the helmet tells them — with evidence — whether the weld is good. No clipboard. No rework discovered an hour later. No guessing.

**ForgeSight HUD: the F-35 helmet, for the shop floor.**

---

## 2. ForgeSight Robotics — Autonomous Lights-Out Welding

**File:** `docs/FORGESIGHT_ROBOTICS_LIGHTS_OUT.md` (pushed to GitHub, commit 9127b455)

### 2.1 The idea

A welding cell that doesn't need a welder standing in front of it.

The robot lays the weld. ForgeSight's vision stack watches every millimeter of it — the same SAM 3.1 segmentation and Muse Spark reasoning from the HUD helmet, now mounted on the cell. And a TITAN agentic inspector catalogs every weld and every decision it makes, with evidence, over Athere Mesh.

Lights out. The shop goes dark, the cell keeps welding, and in the morning there's a complete record of everything that happened — every bead, every verdict, every frame that proves it.

The human doesn't disappear. The human moves up a level: from holding the torch to approving the work. The cell welds; the inspector verifies; the human releases.

### 2.2 The cell

| Component | Role |
|---|---|
| 6-axis robotic arm | Holds the torch; follows the weld path from the CAD model and WPS |
| ForgeSight vision stack | Cameras (visible + IR + weld-pool) watch the arc, the puddle, and the bead in real time |
| Weld power source | Closed-loop control — amps, volts, wire feed adjusted live from what the vision stack sees |
| Positioner / turntable | Rotates the workpiece so the robot always welds in the best position |
| Fume extraction | Runs with the cell; air quality monitored, cell pauses if extraction fails |
| Safety interlocks | Light curtains, fencing, e-stop; the cell cannot run with a person inside |

### 2.3 The agentic inspector (TITAN)

One TITAN agent owns verification for the whole cell. It is built on RUNE's role — the verifier — with ECHO watching over it.

**What the inspector does, for every weld:**
1. **Watches** — receives the vision feed, the weld parameters, and the WPS for the joint.
2. **Judges** — VERIFIED, REVIEW REQUIRED, or MANUAL, using the same evidence rules as ForgeSight v1.0. No unsupported verdicts, ever.
3. **Catalogs** — writes every weld and every decision to the record: joint, WPS, parameters, frames, verdict, and the evidence behind it. The catalog is the product.
4. **Acts** — a REVIEW REQUIRED weld stops the cell and flags it for human review. A VERIFIED weld lets the cell move to the next joint. A pattern of defects (same joint, same fault) halts the run and calls for a human.
5. **Reports** — morning report: welds completed, pass rate, defects found, decisions made, and the evidence for each.

**The TITAN structure, applied to the cell:**

| Agent | Role in the cell |
|---|---|
| RUNE (Inspector) | Verifies every weld against the WPS; catalogs every decision with evidence |
| ECHO (Watcher) | Watches the inspector and the cell; flags drift, anomalies, and anything the inspector missed |
| LOOM (Allocator) | Allocates power, compute, and cell time; queues the night's jobs |
| Sentinel (Gate) | Human-approval gate — nothing ships without a human release |
| NYX (Builder) | Never deployed alone — LOOM, RUNE, and ECHO go with him, per the original design |

### 2.4 Athere Mesh — how the cell talks

The cell's agents don't talk in paragraphs. They talk over Athere Mesh — the deterministic resonance bus (Redis + Tailscale), zero-token agent-to-agent communication.

- **Vision stack → Inspector:** frames, measurements, and parameters, as structured data — not natural language.
- **Inspector → Robot controller:** verdicts and corrections (slow down, adjust angle, stop) as commands.
- **Inspector → Catalog:** every decision, written to the ledger the moment it's made.
- **Cell → Shop:** status and morning report over the local mesh. No cloud dependency — the cell runs if the internet is down.
- **Deterministic sandbox:** the cell operates inside TITAN's gates. An agent can't act outside its authority, and every action leaves a receipt.

### 2.5 Lights-out operation

**Night shift, no humans on the floor:**

1. **Load** — the operator loads the day's parts, confirms the job queue, and leaves.
2. **Run** — the cell welds through the queue. Vision watches, inspector judges, catalog records.
3. **Stop conditions** — the cell stops itself on: a REVIEW REQUIRED weld, a defect pattern, a sensor fault, a fume-extraction failure, or any interlock trip.
4. **Morning** — the operator opens the report: what got welded, what passed, what needs a human, and the evidence for all of it.

**Safety:** lights-out welding follows ANSI/RIA R15.06 (industrial robot safety) — fenced cell, interlocked access, monitored e-stop. The cell is designed so that the most dangerous thing in the shop at 2 AM is a machine that stops itself.

### 2.6 Research questions

1. **Robot arm selection** — payload, reach, and repeatability for the target joint sizes; weld-rated arm vs. general-purpose arm.
2. **Vision on a moving torch** — keeping SAM 3.1 segmentation accurate while the camera moves with the robot.
3. **Closed-loop control latency** — how fast can the vision stack correct the robot before the bead goes out of spec?
4. **Blind joints on a robot** — the HUD's see-through AR, applied to the cell: CAD-registered joint tracking for joints the cell camera can't see directly.
5. **Inspector accuracy** — false-positive and false-negative rates vs. a human inspector on the same welds.
6. **Catalog scale** — how the weld ledger grows over a production run, and how it's searched and audited.
7. **Certification path** — what a lights-out weld record must contain for a customer or auditor to accept it.

### 2.7 Robotics research phases

**Phase 0 | Research & Cell Design** — Robot arm survey, cell layout, safety interlock design. Vision stack bench test on recorded robot-weld footage. Standard: a cell design on paper, with a safety plan and a parts list.

**Phase 1 | Vision on the Robot** — Cameras on the arm; ForgeSight vision tracking a live robot weld. Inspector judging welds in real time, cataloging decisions. Standard: the inspector's verdicts match a human inspector's on the same welds.

**Phase 2 | Closed-Loop Control** — Inspector corrections fed back to the robot live (speed, angle, parameters). Standard: a deliberate disturbance (gap change, fit-up error) is corrected mid-weld or flagged and stopped.

**Phase 3 | Lights-Out Trial** — Unattended overnight runs with a test queue. Standard: three consecutive lights-out nights with a complete catalog, zero unsupported VERIFIED conclusions, and every stop condition working.

**Phase 4 | Production Path** — Hardened cell, certified safety, customer-facing weld records. Standard: a customer accepts a lights-out weld record as proof of quality.

### 2.8 Relationship between the helmet and the cell

The helmet and the cell share one brain. The helmet puts the verification in front of a human welder; the cell puts it in front of a robot. Same vision stack, same inspector logic, same evidence rules, same catalog. A shop can run both: humans on the custom work, the cell on the repeat work, one record covering all of it.

### 2.9 Robotics definition of success

The shop closes at 5 PM. The cell welds all night. At 7 AM the operator opens the report and sees every weld, every decision, and the evidence for each — and trusts it enough to ship the parts.

**ForgeSight Robotics: the welder goes home. The inspector never sleeps.**

---

# PART THREE — WHAT WAS DELIVERED AND WHAT'S STILL OPEN

## Delivered on December 6, 2026

| Item | Where it lives |
|---|---|
| ForgeSight HUD helmet spec v2.0 (F-35-style HUD, AR see-through, blind-weld guide, glove haptics, OSHA + polymers, Bluetooth pairing) | GitHub: `docs/FORGESIGHT_HUD_HELMET_v2.0.md` |
| ForgeSight Robotics lights-out research project (cell, TITAN inspector, Athere Mesh, research questions, phases) | GitHub: `docs/FORGESIGHT_ROBOTICS_LIGHTS_OUT.md` |
| This master document (the ask and the solutions, in full) | GitHub: `docs/FORGESIGHT_MASTER_ASK_AND_SOLUTIONS.md` |
| HUD helmet concept image | `~/workspace/forgesight/media-generation-forgesight-hud-helmet-concept-0-7be8c219-d90b-4b2b-8187-e09ad575b59e.webp` |
| Original v1.0 roadmap | GitHub: `docs/FORGESIGHT_MASTER_BUILD_ROADMAP_v1.0.md` (untouched) |

**GitHub commits on main (justinevans4040-cloud/ForgeSight):**
- 77c5a8ea — HUD helmet v2.0 spec
- d7a3401f — AR see-through, blind-weld angle guide, added capabilities
- d32113c1 — glove haptics for optimal angle by weld type
- 71b3941e — OSHA safety certification + lightweight advanced polymers
- 9127b455 — Bluetooth camera pairing + robotics lights-out research project

## Still open — decisions and work ahead

- **Hardware selection:** ADF + waveguide display options, camera modules, glove haptic motors, battery — survey in HUD Phase 0.
- **Robot arm selection:** payload, reach, repeatability — research question 1, Robotics Phase 0.
- **HUD mockups:** frame-by-frame visuals of what the welder sees — HUD Phase 0.
- **Inspector accuracy baseline:** how the TITAN inspector's verdicts compare to a human inspector on the same welds — Robotics Phase 1.
- **Certification paths:** third-party helmet certification (before field trials) and what a lights-out weld record must contain for a customer or auditor — Robotics research question 7.
- **Pricing and business model:** not yet set for either product. ForgeSight v1.0 was a hackathon concept; the helmet and the cell are new product lines with no price attached yet.
- **Vercel/hosting, SBIR, or funding angles:** none attached to ForgeSight yet. The NSF SBIR path Justin is pursuing for ForgeFront/TITAN could apply here — not yet decided.

---

*ForgeSight | ForgeFront Systems | Wake Industries*
*Master Document — The Ask and the Solutions | December 6, 2026*
