# FORGESIGHT — EVERYTHING BUILT SO FAR AND LOGICAL NEXT STEPS
**ForgeFront Systems | Wake Industries**

**Date:** December 6, 2026
**Directed by:** Justin Evans
**Repo:** justinevans4040-cloud/ForgeSight (private as of this writing — public switch pending, see §4)

---

# PART ONE — WHAT'S BEEN BUILT

## 1. The product line in one paragraph

ForgeSight started as a docs-only Meta Hackathon concept for a phone-based CNC setup guardian (v1.0 roadmap, October 2026). On December 6, 2026, Justin redirected it into a welding product line with two products that share one brain:

1. **ForgeSight HUD** — a welding helmet with an F-35-style heads-up display, augmented reality, and a haptic glove.
2. **ForgeSight Robotics** — an autonomous lights-out welding cell, verified by a TITAN agentic inspector over Athere Mesh.

Both are documented in the repo. Nothing from v1.0 was deleted; the original roadmap is preserved unchanged.

---

## 2. Document 1 — ForgeSight HUD Helmet spec v2.0

**File:** `docs/FORGESIGHT_HUD_HELMET_v2.0.md` (14,139 bytes)
**GitHub commits:** 77c5a8ea, d7a3401f, d32113c1, 71b3941e, 9127b455

### What it is

A welding helmet modeled on the F-35's helmet-mounted display system. The pilot doesn't look down at a dashboard — the data is projected onto the visor, where the pilot is already looking. The welder works the same way: hands full, eyes on the puddle, head down in the hood. The verification brain from v1.0 (see, understand, compare, verify, document — every conclusion backed by evidence) moves off the phone and into the visor.

### What the welder sees in the visor

| HUD element | What it shows |
|---|---|
| Weld path line | The joint line, highlighted — where the bead goes, where it ends |
| Travel speed | Live speed vs. target band; green in band, amber drifting, red out of spec |
| Torch angle | Work angle and travel angle vs. the WPS (welding procedure specification) |
| Heat input | Live amps/volts, computed heat input vs. the allowed window |
| Bead profile | Weld-pool width and shape vs. the required profile |
| Defect flags | Undercut, porosity risk, lack of fusion — flagged the instant the camera sees it |
| See-through joint | The hidden side of the joint, rendered from the CAD model — root, backside, far wall of a pipe |
| Optimal-angle guide | A ghost torch at the ideal angle and direction; your torch aligns to it |
| Step / work order | Current joint, pass number, what's next |
| Verdict | VERIFIED / REVIEW REQUIRED / MANUAL — same three statuses as v1.0 |

The puddle is always the hero. The HUD is a co-pilot, not a dashboard.

### F-35 parallels (deliberate)

Helmet-mounted display on the visor; distributed aperture (cameras see through arc glare, the way the F-35 sees through the airframe); sensor fusion (visible + IR + weld-pool camera into one overlay); look-to-aim (joint tracking follows the welder's head); voice control (hands are busy); night vision built into the helmet.

### Augmented reality: see-through and blind welds

- **See through the part.** The helmet registers the workpiece against its CAD model and renders the hidden side of the joint in the visor — the root, the backside, the far wall of a pipe.
- **Blind welds, made visible.** Pipe joints, inside corners, overhead, tight assemblies — anywhere the joint is out of direct sight. The HUD shows the joint line, the root gap, and torch position relative to it.
- **Optimal-angle guide.** A translucent ghost torch floats at the ideal work angle, travel angle, and stick-out for the current joint and WPS. Drift and it turns amber, then red.
- **Fit-up check before the arc.** Before striking, the helmet measures the real joint — root gap, bevel angle, misalignment — against the WPS and says GO or FIX IT.

### Additional capabilities

Thermal overlay (interpass temperature, cooling rate, heat-affected zone); weld-pool magnification for fine TIG work; multi-pass tracking (pass, layer, what's left, interpass temp between every pass); post-pass scan (bead checked against spec the second the pass ends); remote expert view (a supervisor sees what the welder sees and draws on the visor); record and playback (every weld with its HUD data, for training and certification evidence); air and fume warning (particulate sensor, alerts when fume levels rise); process-aware shade (ADF adapts to MIG, TIG, or stick, and to amperage); offline mode (works with no shop network, syncs later); digital twin sync (every weld written back to the part's digital twin, as-built, pass by pass).

### Glove haptics — optimal angle by weld type

The visor shows the angle. The glove feels it. Vibration motors in the welding glove give directional cues while the welder works:

| Weld type / position | Optimal angle the glove holds you to |
|---|---|
| MIG, flat (1G/1F) | Push 10–15° travel, 90° work angle |
| MIG, vertical up (3G) | Push 5–10°, slight weave |
| TIG, flat (1G) | Push 15–20° travel, 90° work, tight arc |
| TIG, pipe (5G/6G) | Angle follows the clock position — glove re-tunes as you walk the pipe |
| Stick, flat (1G) | Drag 15–30° travel, 90° work |
| Stick, overhead (4G) | Drag 10–15°, short arc, tight control |
| Overhead / out-of-position | Tighter tolerance band — smaller drift allowed before the glove speaks |

How it feels: silent in band; soft pulse on the side to correct toward when drifting (thumb side = tilt forward, pinky side = tilt back); firm double-buzz out of spec. Short pulse = angle, long pulse = travel speed, so the welder knows what to fix without looking. The glove reads torch angle live from the helmet cameras + IMU and compares it to the WPS profile for the joint being welded. Change the joint or the process and the glove re-tunes automatically — the welder never programs anything.

The point: visor is for information, glove is for instinct. In a blind weld, the overlay does the seeing while the glove does the steering.

### Safety certification and weight

**OSHA rated, no exceptions — PPE first, computer second.**
- OSHA 29 CFR 1910.252(b)(2) and 1910.133 (eye and face protection for welding).
- ANSI/ISEA Z87.1+ high-impact rated visor and filter, optical class 1.
- ANSI/ISEA Z89.1 hard-hat compatible.
- Auto-darkening filter, shade 5–13, fail-dark — if the electronics die, the filter still darkens.
- PAPR respirator compatible.
- Third-party tested and certified before any field trial; no uncertified helmet goes on a welder's head.

**Lightweight by design.** A standard auto-darkening hood runs about 1 lb (450–500 g). The HUD, cameras, and sensors add weight — the polymers take it back: carbon-fiber-reinforced shell; glass-filled nylon and polycarbonate frame, molded not machined. Weight budget: under 2 lbs (900 g) on the head, total. Battery, the heaviest part, rides on the belt. Weight balanced over the crown, not hanging off the front. The rule: the tech must never make the helmet heavier or less safe than the hood it replaces.

### Bluetooth camera pairing

External cameras pair to the helmet over Bluetooth, no cables: a second-angle shop camera, a borescope for inside pipe, a supervisor's tablet camera. Pair once, auto-connect after. The helmet fuses every paired feed into the same overlay.

### Hardware stack

Auto-darkening filter (ADF) shade 5–13, optical class 1; waveguide / micro-OLED display; front cameras (visible-light + IR weld-pool camera, shielded from spatter); IMU head tracking; voice mic + bone-conduction audio; Bluetooth camera pairing; haptic glove (belt-battery powered); belt battery pack, full-shift runtime, hot-swappable; shop link (Wi-Fi / local mesh); carbon-fiber-reinforced advanced polymer shell, ANSI Z87.1+ rated, hard-hat and respirator compatible.

### Software stack (the v1.0 brain, re-homed)

Meta SAM 3.1 (segments the joint, the bead, the puddle, frame by frame); Meta Muse Spark 1.3 (reasons about the weld: is this bead within the WPS? Why not? What to change?); ForgeSight Verification System (VERIFIED / REVIEW REQUIRED / MANUAL, rendered live in the visor); WAKE Industrial Core (work orders, WPS library, inspection workflow); Titan / QRA / Sentinel (evidence requirements, human approval, decision accountability); PRAXIS (voice-first, glance-first operator experience); Athere Mesh (shop-wide distribution, local processing). The rule that never changes: every conclusion must be supported by evidence.

### Helmet build phases

- **Phase 0 | Concept & HUD Mock** — HUD layout mockups; weld-path overlay demo on recorded weld video; hardware survey (ADF + waveguide options, camera modules, battery). Standard: the mockup is readable at a glance and the puddle stays the hero.
- **Phase 1 | Bench Prototype** — Camera rig + display on a bench helmet, no live arc. SAM 3.1 segments joints and beads from recorded weld footage. Travel speed + angle computed from camera tracking. Standard: joint and bead tracked correctly on real footage.
- **Phase 2 | Live-Arc Prototype** — Full helmet, live welding. ADF + HUD under arc light. Real-time defect flags with recorded evidence. Voice commands ("next pass", "mark defect", "show WPS"). Standard: a deliberate defect is flagged live, with the frame that proves it.
- **Phase 3 | Field Trials** — Real welders, real shop, real jobs. WPS compliance measured pass by pass. Verification reports per weld, per welder, per job. Standard: three consecutive trial days with zero unsupported VERIFIED conclusions.
- **Phase 4 | Production Path** — Hardened shell, certified optics, full-shift battery, shop deployment kit. Standard: a welder can put it on, strike an arc, and trust what it says.

### Helmet definition of success

A welder strikes an arc, watches the HUD, finishes the pass, and the helmet tells them — with evidence — whether the weld is good. No clipboard. No rework discovered an hour later. No guessing.

---

## 3. Document 2 — ForgeSight Robotics: autonomous lights-out welding

**File:** `docs/FORGESIGHT_ROBOTICS_LIGHTS_OUT.md` (7,761 bytes)
**GitHub commit:** 9127b455

### What it is

A welding cell that doesn't need a welder standing in front of it. The robot lays the weld. ForgeSight's vision stack watches every millimeter of it — the same SAM 3.1 and Muse Spark reasoning from the helmet, now mounted on the cell. A TITAN agentic inspector catalogs every weld and every decision it makes, with evidence, over Athere Mesh. Lights out: the shop goes dark, the cell keeps welding, and in the morning there's a complete record — every bead, every verdict, every frame that proves it.

The human doesn't disappear. The human moves up a level: from holding the torch to approving the work. The cell welds; the inspector verifies; the human releases.

### The cell

| Component | Role |
|---|---|
| 6-axis robotic arm | Holds the torch; follows the weld path from the CAD model and WPS |
| ForgeSight vision stack | Cameras (visible + IR + weld-pool) watch the arc, the puddle, and the bead in real time |
| Weld power source | Closed-loop control — amps, volts, wire feed adjusted live from what the vision stack sees |
| Positioner / turntable | Rotates the workpiece so the robot always welds in the best position |
| Fume extraction | Runs with the cell; air quality monitored, cell pauses if extraction fails |
| Safety interlocks | Light curtains, fencing, e-stop; the cell cannot run with a person inside |

### The agentic inspector (TITAN)

One TITAN agent owns verification for the whole cell, built on RUNE's role — the verifier — with ECHO watching over it.

For every weld it: watches (vision feed, weld parameters, WPS); judges (VERIFIED, REVIEW REQUIRED, or MANUAL, same evidence rules as v1.0, no unsupported verdicts); catalogs (joint, WPS, parameters, frames, verdict, and the evidence behind it — the catalog is the product); acts (REVIEW REQUIRED stops the cell and flags human review; VERIFIED moves to the next joint; a defect pattern halts the run and calls for a human); reports (morning report: welds completed, pass rate, defects found, decisions made, evidence for each).

| Agent | Role in the cell |
|---|---|
| RUNE (Inspector) | Verifies every weld against the WPS; catalogs every decision with evidence |
| ECHO (Watcher) | Watches the inspector and the cell; flags drift, anomalies, anything the inspector missed |
| LOOM (Allocator) | Allocates power, compute, and cell time; queues the night's jobs |
| Sentinel (Gate) | Human-approval gate — nothing ships without a human release |
| NYX (Builder) | Never deployed alone — LOOM, RUNE, and ECHO go with him, per the original design |

### Athere Mesh — how the cell talks

The cell's agents don't talk in paragraphs. They talk over Athere Mesh — the deterministic resonance bus (Redis + Tailscale), zero-token agent-to-agent communication. Vision stack → Inspector: frames, measurements, parameters as structured data. Inspector → Robot controller: verdicts and corrections as commands. Inspector → Catalog: every decision written to the ledger the moment it's made. Cell → Shop: status and morning report over the local mesh. No cloud dependency — the cell runs if the internet is down. Deterministic sandbox: the cell operates inside TITAN's gates; an agent can't act outside its authority, and every action leaves a receipt.

### Lights-out operation

1. **Load** — the operator loads the day's parts, confirms the job queue, and leaves.
2. **Run** — the cell welds through the queue. Vision watches, inspector judges, catalog records.
3. **Stop conditions** — the cell stops itself on: a REVIEW REQUIRED weld, a defect pattern, a sensor fault, a fume-extraction failure, or any interlock trip.
4. **Morning** — the operator opens the report: what got welded, what passed, what needs a human, and the evidence for all of it.

Safety: ANSI/RIA R15.06 (industrial robot safety) — fenced cell, interlocked access, monitored e-stop. The cell is designed so the most dangerous thing in the shop at 2 AM is a machine that stops itself.

### Research questions

1. Robot arm selection — payload, reach, repeatability; weld-rated arm vs. general-purpose arm.
2. Vision on a moving torch — keeping SAM 3.1 segmentation accurate while the camera moves with the robot.
3. Closed-loop control latency — how fast can the vision stack correct the robot before the bead goes out of spec?
4. Blind joints on a robot — the HUD's see-through AR, applied to the cell: CAD-registered joint tracking for joints the cell camera can't see directly.
5. Inspector accuracy — false-positive and false-negative rates vs. a human inspector on the same welds.
6. Catalog scale — how the weld ledger grows over a production run, and how it's searched and audited.
7. Certification path — what a lights-out weld record must contain for a customer or auditor to accept it.

### Robotics research phases

- **Phase 0 | Research & Cell Design** — Robot arm survey, cell layout, safety interlock design. Vision stack bench test on recorded robot-weld footage. Standard: a cell design on paper, with a safety plan and a parts list.
- **Phase 1 | Vision on the Robot** — Cameras on the arm; ForgeSight vision tracking a live robot weld. Inspector judging welds in real time, cataloging decisions. Standard: the inspector's verdicts match a human inspector's on the same welds.
- **Phase 2 | Closed-Loop Control** — Inspector corrections fed back to the robot live (speed, angle, parameters). Standard: a deliberate disturbance (gap change, fit-up error) is corrected mid-weld or flagged and stopped.
- **Phase 3 | Lights-Out Trial** — Unattended overnight runs with a test queue. Standard: three consecutive lights-out nights with a complete catalog, zero unsupported VERIFIED conclusions, and every stop condition working.
- **Phase 4 | Production Path** — Hardened cell, certified safety, customer-facing weld records. Standard: a customer accepts a lights-out weld record as proof of quality.

### Relationship between the helmet and the cell

The helmet and the cell share one brain. The helmet puts the verification in front of a human welder; the cell puts it in front of a robot. Same vision stack, same inspector logic, same evidence rules, same catalog. A shop can run both: humans on the custom work, the cell on the repeat work, one record covering all of it.

### Robotics definition of success

The shop closes at 5 PM. The cell welds all night. At 7 AM the operator opens the report and sees every weld, every decision, and the evidence for each — and trusts it enough to ship the parts.

---

## 4. Document 3 — Master document: the ask and the solutions

**File:** `docs/FORGESIGHT_MASTER_ASK_AND_SOLUTIONS.md` (27,698 bytes)
**GitHub commit:** 9f068fe8

Records all six directions Justin gave on December 6 (the F-35 HUD helmet; AR see-through and blind-weld angles plus added abilities; glove haptics; OSHA + polymers; Bluetooth pairing and the robotics project; this document itself) and every solution built in response, in full. It is the single reference that ties the helmet spec and the robotics spec together.

---

## 5. Visuals — prototype concept images

All generated December 6, 2026, saved in `~/workspace/forgesight/`. The first concept image came before the detailed set; the v2 set was redone at Justin's direction with more detail and feature descriptions.

### Original concept image

- `media-generation-forgesight-hud-helmet-concept-0-7be8c219-....webp` — matte black/gunmetal welding hood, cyan HUD graphics on the visor (weld-path line, speed/angle readouts, green VERIFIED), welder striking an arc.

### Detailed set, round 1

- Exterior (`...-helmet-exterior-0-6546afa3-....webp`) — carbon-fiber shell, ForgeFront winged emblem, cameras, HUD glow in the visor, belt battery.
- Interior / wearer's view (`...-helmet-interior-pov-0-83dd80eb-....webp`) — pipe weld with ghost torch, travel speed / torch angle / heat input readouts, VERIFIED badge, weld-path line.
- Cutaway (`...-helmet-cutaway-0-94b28c66-....webp`) — shell layers, waveguide display, cameras, headgear, belt battery, haptic glove with finger motors.

### Detailed set, round 2 (current)

- Exterior v2 (`...-helmet-exterior-v2-0-f56b1f16-....webp`) — carbon-fiber weave, VIS-CAM 4K forehead camera, IR-CAM side cameras, WELD-POD camera, ForgeFront emblem, 24V belt battery, arc mode and temperature readouts on the visor.
- Interior POV v2 (`...-helmet-interior-pov-0-056117e9-....webp`) — full HUD: travel speed 6.2 mm/s, torch angle 32°, heat input 1.18 kJ/mm, bead width 5.4 mm, ghost torch at ideal 30°, dashed weld-path line, thermal color scale, hidden root pass wireframe marked HIDDEN / VERIFIED, porosity defect warning, PASS 2 of 3, VERIFIED badge, shade 11.
- Cutaway v2 (`...-helmet-cutaway-v2-0-390fdf1f-....webp`) — fully labeled engineering diagram: carbon-fiber shell, visor assembly, optical shield, auto-darkening filter (1024-zone LCD array), visible-light and infrared camera modules, IMU head-tracking sensor, bone-conduction audio pad, ventilation channels with micro-fans, particulate fume sensor, flex cable harness, belt battery with management system and USB-C charging; haptic glove with fingertip vibration motors, palm haptic motor, flex wiring, Kevlar-reinforced leather palm, silicone grip pads, flame-resistant driver board.

**Accuracy flag:** the generator invented the model names on the cutaway v2 ("WHX-9000" helmet, "GH-7" glove) and some of the spec numbers in its labels. The features and layout match the spec, but those names and numbers are placeholders until real hardware is picked. The HUD numbers in the interior POV v2 (speed, angle, heat input, bead width) are illustrative example values, not measured data.

---

## 6. Repo state and commits

**Repo:** justinevans4040-cloud/ForgeSight — contains only the `docs/` folder with four markdown files. No code, no secrets, nothing sensitive.

| File | Size |
|---|---|
| docs/FORGESIGHT_MASTER_BUILD_ROADMAP_v1.0.md | 13,311 bytes (original, untouched) |
| docs/FORGESIGHT_HUD_HELMET_v2.0.md | 14,139 bytes |
| docs/FORGESIGHT_ROBOTICS_LIGHTS_OUT.md | 7,761 bytes |
| docs/FORGESIGHT_MASTER_ASK_AND_SOLUTIONS.md | 27,698 bytes |

**Commits on main, December 6, 2026:**
- 77c5a8ea — HUD helmet v2.0 spec
- d7a3401f — AR see-through, blind-weld angle guide, added capabilities
- d32113c1 — glove haptics for optimal angle by weld type
- 71b3941e — OSHA safety certification + lightweight advanced polymers
- 9127b455 — Bluetooth camera pairing + robotics lights-out research project
- 9f068fe8 — master document: the ask and the solutions

### Public switch — pending

On December 6, Justin directed the repo be made public so anyone he sends there can view it. The switch is **not yet done**: flipping a private repo to public needs a GitHub web sign-in, which the GitHub connector tools can't do. A browser task is waiting on Justin's GitHub sign-in (secure entry card in chat) to open the repo settings and change visibility. Once the sign-in is entered, the task continues on its own. The repo holds only documentation, so making it public is safe.

---

# PART TWO — LOGICAL NEXT STEPS

Ordered by what unlocks the most, soonest. Nothing here is started — each needs Justin's pick.

## Step 1 — Finish making the repo public

Enter the GitHub sign-in on the card already in chat. The waiting browser task flips ForgeSight to public and reports back. Then anyone Justin sends to the repo can read the specs. Cost: nothing. Blocks: nothing else, but the public link is the thing other people will actually open.

## Step 2 — Pick the first product to build: helmet or cell

The two products share one brain, but they don't start the same way. The helmet is the faster first build (a human welder, a bench helmet, recorded weld footage — no robot arm to buy). The cell is the bigger payoff (lights-out production) but needs the arm, the cell build, and the safety fencing first. Justin's call: helmet first, cell first, or both in parallel.

## Step 3 — Helmet Phase 0: concept and hardware survey

The work the spec already defines: HUD layout mockups (frame-by-frame, what the welder sees); weld-path overlay demo on recorded weld video; hardware survey — ADF + waveguide display options, camera modules, glove haptic motors, battery. This is the cheapest step that turns the spec into something a welder can react to. Standard: the mockup is readable at a glance and the puddle stays the hero.

## Step 4 — Robotics Phase 0: cell design and arm survey

The work the robotics spec already defines: robot arm survey (payload, reach, repeatability; weld-rated vs. general-purpose); cell layout; safety interlock design; vision stack bench test on recorded robot-weld footage. Standard: a cell design on paper, with a safety plan and a parts list.

## Step 5 — Set real names and real numbers

The cutaway v2 invented model names ("WHX-9000", "GH-7") and some spec numbers. Before any hardware is ordered or any pitch goes out, pick real product names and real target specs (weight, battery runtime, camera resolution, shade range). This is a naming-and-spec decision, not engineering — but it has to happen before the visuals or docs go in front of anyone else.

## Step 6 — Certification paths

Two separate tracks, both started early because they take time: (a) helmet third-party certification (OSHA / ANSI Z87.1+ / Z89.1) before any field trial — no uncertified helmet goes on a welder's head; (b) what a lights-out weld record must contain for a customer or auditor to accept it (robotics research question 7). The certification requirements will shape hardware choices, so they belong before ordering parts, not after.

## Step 7 — Pricing and business model

Not set for either product. ForgeSight v1.0 was a hackathon concept; the helmet and the cell are new product lines with no price attached. Options to decide later: helmet as a product sale, the cell as a product or a service, the inspector/catalog as a subscription. Not urgent — but no pitch, no investor deck, and no customer conversation can happen without at least a direction here.

## Step 8 — Funding angle

The NSF SBIR path Justin is already pursuing for ForgeFront/TITAN could apply to ForgeSight — a welding-helmet and lights-out cell with an agentic inspector is a defensible Phase I story. Not yet decided, and the SBIR primary-employment rule (founder >50% employed by his own company) conflicts with the full-time Haas job starting mid-to-late December, so the timing needs the same care as the TITAN pitch. The NSF SBIR full proposal deadline is March 4, 2027.

## Step 9 — Helmet Phase 1: bench prototype

Camera rig + display on a bench helmet, no live arc. SAM 3.1 segments joints and beads from recorded weld footage; travel speed + angle computed from camera tracking. Standard: joint and bead tracked correctly on real footage. This is the first step that produces real evidence the vision stack works — everything after it depends on it.

## Step 10 — Robotics Phase 1: vision on the robot

Cameras on the arm; ForgeSight vision tracking a live robot weld; inspector judging welds in real time and cataloging decisions. Standard: the inspector's verdicts match a human inspector's on the same welds. This is the accuracy baseline the whole lights-out claim rests on.

---

## Suggested order, in short

1. Sign in → repo goes public.
2. Pick helmet-first or cell-first (or both).
3. Phase 0 for the pick: HUD mockups + hardware survey (helmet) and/or cell design + arm survey (robotics).
4. Real names, real numbers, certification paths.
5. Pricing direction, funding direction.
6. Phase 1 prototypes: bench helmet, then vision on the robot.

---

*ForgeSight | ForgeFront Systems | Wake Industries*
*Everything Built So Far and Logical Next Steps | December 6, 2026*
