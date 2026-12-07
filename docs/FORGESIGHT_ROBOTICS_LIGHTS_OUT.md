# FORGESIGHT ROBOTICS
## Autonomous Lights-Out Welding — Research Project
**ForgeFront Systems | Wake Industries**

**Project:** ForgeSight Robotics — a welding cell that runs itself, overnight, with the lights out  
**Built on:** ForgeSight HUD vision stack + TITAN + Athere Mesh  
**Status:** Research — December 6, 2026 (Justin Evans)

---

## 1. The Idea

A welding cell that doesn't need a welder standing in front of it.

The robot lays the weld. ForgeSight's vision stack watches every millimeter of it — the same SAM 3.1 segmentation and Muse Spark reasoning from the HUD helmet, now mounted on the cell. And a TITAN agentic inspector catalogs every weld and every decision it makes, with evidence, over Athere Mesh.

Lights out. The shop goes dark, the cell keeps welding, and in the morning there's a complete record of everything that happened — every bead, every verdict, every frame that proves it.

**The human doesn't disappear. The human moves up a level:** from holding the torch to approving the work. The cell welds; the inspector verifies; the human releases.

---

## 2. The Cell

| Component | Role |
|---|---|
| **6-axis robotic arm** | Holds the torch; follows the weld path from the CAD model and WPS |
| **ForgeSight vision stack** | Cameras (visible + IR + weld-pool) watch the arc, the puddle, and the bead in real time |
| **Weld power source** | Closed-loop control — amps, volts, wire feed adjusted live from what the vision stack sees |
| **Positioner / turntable** | Rotates the workpiece so the robot always welds in the best position |
| **Fume extraction** | Runs with the cell; air quality monitored, cell pauses if extraction fails |
| **Safety interlocks** | Light curtains, fencing, e-stop; the cell cannot run with a person inside |

---

## 3. The Agentic Inspector (TITAN)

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
| **RUNE (Inspector)** | Verifies every weld against the WPS; catalogs every decision with evidence |
| **ECHO (Watcher)** | Watches the inspector and the cell; flags drift, anomalies, and anything the inspector missed |
| **LOOM (Allocator)** | Allocates power, compute, and cell time; queues the night's jobs |
| **Sentinel (Gate)** | Human-approval gate — nothing ships without a human release |
| **NYX (Builder)** | Never deployed alone — LOOM, RUNE, and ECHO go with him, per the original design |

---

## 4. Athere Mesh — How the Cell Talks

The cell's agents don't talk in paragraphs. They talk over Athere Mesh — the deterministic resonance bus (Redis + Tailscale), zero-token agent-to-agent communication.

- **Vision stack → Inspector:** frames, measurements, and parameters, as structured data — not natural language.
- **Inspector → Robot controller:** verdicts and corrections (slow down, adjust angle, stop) as commands.
- **Inspector → Catalog:** every decision, written to the ledger the moment it's made.
- **Cell → Shop:** status and morning report over the local mesh. No cloud dependency — the cell runs if the internet is down.
- **Deterministic sandbox:** the cell operates inside TITAN's gates. An agent can't act outside its authority, and every action leaves a receipt.

---

## 5. Lights-Out Operation

**Night shift, no humans on the floor:**

1. **Load** — the operator loads the day's parts, confirms the job queue, and leaves.
2. **Run** — the cell welds through the queue. Vision watches, inspector judges, catalog records.
3. **Stop conditions** — the cell stops itself on: a REVIEW REQUIRED weld, a defect pattern, a sensor fault, a fume-extraction failure, or any interlock trip.
4. **Morning** — the operator opens the report: what got welded, what passed, what needs a human, and the evidence for all of it.

**Safety:** lights-out welding follows ANSI/RIA R15.06 (industrial robot safety) — fenced cell, interlocked access, monitored e-stop. The cell is designed so that the most dangerous thing in the shop at 2 AM is a machine that stops itself.

---

## 6. Research Questions

1. **Robot arm selection** — payload, reach, and repeatability for the target joint sizes; weld-rated arm vs. general-purpose arm.
2. **Vision on a moving torch** — keeping SAM 3.1 segmentation accurate while the camera moves with the robot.
3. **Closed-loop control latency** — how fast can the vision stack correct the robot before the bead goes out of spec?
4. **Blind joints on a robot** — the HUD's see-through AR, applied to the cell: CAD-registered joint tracking for joints the cell camera can't see directly.
5. **Inspector accuracy** — false-positive and false-negative rates vs. a human inspector on the same welds.
6. **Catalog scale** — how the weld ledger grows over a production run, and how it's searched and audited.
7. **Certification path** — what a lights-out weld record must contain for a customer or auditor to accept it.

---

## 7. Research Phases

### Phase 0 | Research & Cell Design
- Robot arm survey, cell layout, safety interlock design.
- Vision stack bench test on recorded robot-weld footage.
- **Standard:** A cell design on paper, with a safety plan and a parts list.

### Phase 1 | Vision on the Robot
- Cameras on the arm; ForgeSight vision tracking a live robot weld.
- Inspector judging welds in real time, cataloging decisions.
- **Standard:** The inspector's verdicts match a human inspector's on the same welds.

### Phase 2 | Closed-Loop Control
- Inspector corrections fed back to the robot live (speed, angle, parameters).
- **Standard:** A deliberate disturbance (gap change, fit-up error) is corrected mid-weld or flagged and stopped.

### Phase 3 | Lights-Out Trial
- Unattended overnight runs with a test queue.
- **Standard:** Three consecutive lights-out nights with a complete catalog, zero unsupported VERIFIED conclusions, and every stop condition working.

### Phase 4 | Production Path
- Hardened cell, certified safety, customer-facing weld records.
- **Standard:** A customer accepts a lights-out weld record as proof of quality.

---

## 8. Relationship to ForgeSight HUD

The helmet and the cell share one brain. The helmet puts the verification in front of a human welder; the cell puts it in front of a robot. Same vision stack, same inspector logic, same evidence rules, same catalog. A shop can run both: humans on the custom work, the cell on the repeat work, one record covering all of it.

---

## 9. Definition of Success

The shop closes at 5 PM. The cell welds all night. At 7 AM the operator opens the report and sees every weld, every decision, and the evidence for each — and trusts it enough to ship the parts.

**ForgeSight Robotics: the welder goes home. The inspector never sleeps.**

*ForgeSight Robotics | ForgeFront Systems | Wake Industries*
*Research Project | December 6, 2026*
