# FORGESIGHT
## Master Build Roadmap | Version 1.0
**ForgeFront Systems | Wake Industries**

**Project:** ForgeSight, Visual Setup Guardian  
**Competition:** Meta Global AI Developer Hackathon  
**Build Window:** October 26 – November 4, 2026  
**Primary Theme:** Push the Frontier  
**Target Track:** Indie Developer  
**Objective:** Deliver a working, demonstrable industrial AI product with a strong competitive submission.

---

## 1. Product Mission

ForgeSight is an AI-powered visual verification system for CNC manufacturing.

The operator uses a phone camera to examine a physical machine setup. ForgeSight compares what it sees against the engineering drawing, setup instructions, and inspection requirements.

It identifies correct conditions, highlights discrepancies, requests operator confirmation where necessary, and produces a documented verification report.

**Our defining principle: Every conclusion must be supported by evidence.**

The product is designed around five capabilities:

1. **See:** Identify workpieces, tooling, clamps, fixtures, and other physical components.
2. **Understand:** Interpret drawings, setup instructions, and manufacturing requirements.
3. **Compare:** Evaluate the physical configuration against the documented requirements.
4. **Verify:** Distinguish confirmed conditions from discrepancies and items requiring manual verification.
5. **Document:** Produce a traceable setup and inspection-readiness report.

## 2. Existing Intellectual Property

ForgeSight will combine carefully selected capabilities from the existing ForgeFront ecosystem.

| Existing Asset | Contribution |
|---|---|
| WAKE Industrial Core | Industrial workflows and operational structure |
| WakeCodex | Organized execution and verification practices |
| Titan / QRA / Sentinel | Evidence requirements, human approval, and decision accountability |
| PRAXIS | Mobile interaction and operator experience patterns |
| Athere Mesh | Future distributed and local processing capabilities |
| Manufacturing expertise | CNC setup, inspection, GD&T, and practical shop-floor requirements |

Existing systems remain independent. ForgeSight becomes its own product, incorporating approved, relevant capabilities without altering the original systems.

## 3. Primary Intelligence

**Meta SAM 3.1: Visual Recognition**

Identifies and visually highlights physical machine components, including stock, clamps, tooling, and fixtures.

**Meta Muse Spark 1.3: Engineering Reasoning**

Interprets engineering documents, evaluates visible configurations, and explains findings.

**ForgeSight Verification System: Decision Control**

Reconciles observations with documented requirements and assigns each finding one of three statuses:

- **VERIFIED:** Required evidence supports the finding.
- **REVIEW REQUIRED:** A discrepancy or unresolved condition requires attention.
- **MANUAL / UNKNOWN:** Additional operator inspection or information is necessary.

Every finding includes its evidence, expected condition, observed condition, and required next action.

---

## 4. Product Scope

### Required for the Competition

- Mobile-friendly ForgeSight application.
- Camera image capture.
- Engineering drawing and setup-sheet loading.
- Physical component identification and highlighting.
- Drawing-to-setup comparison.
- Detection of deliberately introduced setup discrepancies.
- Operator confirmation controls.
- First-article inspection planning.
- Saved verification reports.
- Repeatable demonstration using actual physical objects.

### Future Product Expansion

- Continuous video analysis.
- Hands-free voice interaction.
- Local intelligence through Muse Glimmer.
- Athere Mesh integration.
- Multiple machine and fixture profiles.
- Shop-wide quality monitoring.
- Historical comparison of setups.
- Manufacturing system integrations.

The competition build focuses entirely on completing the required capabilities.

---

## 5. Execution Roadmap

### Phase 0 | October 17–25
**Foundation and Competition Readiness**

Establish everything required to begin the official build.

- Submit the Meta hackathon application.
- Confirm participation and competition requirements.
- Establish the ForgeSight GitHub repository under justinevans4040-cloud.
- Identify existing intellectual property suitable for reuse.
- Record existing project versions and ownership.
- Select one representative CNC job.
- Prepare a sample engineering drawing and setup sheet.
- Assemble a physical demonstration fixture with stock and clamps.
- Define expected results for correct and incorrect configurations.
- Finalize the application's screen layout and inspection workflow.

**Completion Standard:** Competition entry underway, project structure established, demonstration materials prepared, and product requirements finalized.

### Phase 1 | October 26–27
**Establish Visual Intelligence**

Deliver the first functioning visual analysis.

- Connect ForgeSight to Meta SAM 3.1.
- Capture an image from the phone.
- Identify the workpiece, clamps, fixture, and tooling.
- Highlight identified components directly in the image.
- Preserve the image and identified evidence for comparison.

**Completion Standard:** ForgeSight successfully recognizes and highlights the intended physical components in a real setup.

### Phase 2 | October 28–29
**Engineering Understanding**

Connect physical observations with engineering requirements.

- Integrate Meta Muse Spark 1.3.
- Load the selected engineering drawing.
- Read setup instructions and documented requirements.
- Establish the expected configuration.
- Compare visible components against those expectations.
- Produce clear findings with supporting evidence.

**Completion Standard:** ForgeSight explains what the setup should contain, what it observes, and where the two differ.

### Phase 3 | October 30–31
**Verification and Operator Experience**

Turn visual reasoning into an operational product.

- Implement VERIFIED, REVIEW REQUIRED, and MANUAL / UNKNOWN findings.
- Require evidence for verification decisions.
- Add operator confirmation and review.
- Enable a second scan of the same setup.
- Detect a moved clamp, reversed workpiece, or missing component.
- Show exactly what changed between inspections.

**Completion Standard:** A deliberate physical change produces an accurate, visible change in the verification results.

### Phase 4 | November 1
**Inspection Planning and Documentation**

Complete the first-article preparation workflow.

- Extract applicable inspection requirements from the drawing.
- Create an organized first-article inspection checklist.
- Identify features, documented tolerances, and proposed measurement methods.
- Include drawing references.
- Record operator confirmations.
- Generate a complete setup verification report.

**Completion Standard:** One inspection produces a readable, traceable report that can be reviewed and retained.

### Phase 5 | November 2
**Validation and Refinement**

Test the product against ten predetermined conditions.

| Test | Required Outcome |
|---|---|
| Correct setup | Verified where supported |
| Clamp moved | Review required |
| Workpiece reversed | Review required |
| Component missing | Review required |
| Component hidden | Manual / Unknown |
| Poor camera image | Rescan requested |
| Incomplete drawing | Manual review |
| Tolerance not measurable from image | Manual measurement |
| Component not recognized | Unknown |
| Intelligence service unavailable | Clear unavailable status |

**Acceptance Targets:**

- All ten cases produce their intended outcomes.
- Zero unsupported VERIFIED conclusions.
- Every reported conclusion references evidence.
- All operator confirmation actions function.
- Three consecutive complete demonstrations succeed.

**Completion Standard:** All acceptance targets met with recorded results.

### Phase 6 | November 3
**Presentation and Final Preparation**

Prepare ForgeSight as a complete competition entry.

- Refine the application interface.
- Confirm clear, consistent product terminology.
- Finalize the product description and architecture overview.
- Record a complete product demonstration.
- Prepare a short explanation of the industrial problem and solution.
- Document which existing capabilities support ForgeSight.
- Demonstrate the use of Meta's models.
- Verify that another reviewer can follow the demonstration without assistance.

**Completion Standard:** The product, demonstration, and submission materials are complete.

### Phase 7 | November 4
**Final Verification and Submission**

- Run the complete demonstration again.
- Confirm all ten evaluation results.
- Confirm mobile access and supporting documentation.
- Review the final presentation and application.
- Submit the required materials before the official deadline.
- Record submission confirmation.
- Preserve the competition build and its final documentation.

**Completion Standard:** ForgeSight is successfully submitted, with a complete and preserved record of the final product.

---

## 6. The Winning Demonstration

The presentation follows one direct sequence.

**Scene 1: The Drawing**

An engineering drawing appears alongside the required machine setup.

**Scene 2: The Machine**

The operator points a phone at the physical setup.

**Scene 3: Visual Recognition**

ForgeSight highlights the workpiece, clamps, fixture, and relevant tooling.

**Scene 4: Verification**

The application compares observed conditions against documented requirements and displays its findings.

**Scene 5: Physical Change**

The operator deliberately moves a clamp or reverses the workpiece.

**Scene 6: Reinspection**

ForgeSight identifies the changed condition and marks it for review, showing the supporting visual evidence.

**Scene 7: Inspection Readiness**

ForgeSight generates the first-article inspection checklist and operator-reviewed verification report.

**The demonstration's central achievement:** A physical change is observed, interpreted, compared against engineering requirements, and documented through an accountable verification process.

---

## 7. Build Management Standards

ForgeSight follows five permanent operating rules.

**1. One authoritative project**

The dedicated ForgeSight repository maintains the current build, supporting documentation, test results, and release history.

**2. Existing intellectual property remains preserved**

Reuse is controlled and documented. Original projects retain their independent identities and existing operation.

**3. Completion requires proof**

A feature is complete only when it functions, produces the intended result, and passes its defined acceptance test.

**4. Each phase closes before the next**

Unfinished foundational work takes priority over adding secondary features.

**5. Every result is traceable**

Verification reports must connect conclusions to observations, documents, and operator decisions.

## 8. Competition Strategy

ForgeSight will compete through three strengths:

**Originality:** Physical machine setup analysis combined with engineering document understanding.

**Practical Value:** A recognizable manufacturing problem, grounded in extensive real-world CNC and quality experience.

**Demonstrable Execution:** A working product that detects a real physical discrepancy and clearly explains its findings.

The presentation will emphasize the functioning product rather than the complexity of the larger ForgeFront ecosystem.

## 9. Final Delivery Requirements

The competition build is complete when the following are delivered:

- Working ForgeSight mobile-friendly application.
- Functional Meta visual recognition and reasoning.
- Drawing-to-setup verification.
- Physical discrepancy demonstration.
- Operator-reviewed inspection workflow.
- First-article planning capability.
- Complete verification report.
- Ten recorded validation results.
- Professional demonstration video.
- Clear product documentation.
- Organized GitHub project.
- Confirmed hackathon submission.

---

## 10. Product Direction Beyond the Hackathon

ForgeSight's long-term objective is to become a manufacturing intelligence product within ForgeFront Systems.

The development progression is:

**Stage 1:** Visual CNC setup verification.

**Stage 2:** First-article preparation and inspection assistance.

**Stage 3:** Multi-machine manufacturing support.

**Stage 4:** Shop-wide quality intelligence and historical analysis.

**Stage 5:** Distributed industrial intelligence through WAKE Industrial Core and Athere Mesh.

Each expansion builds on a proven capability rather than replacing the prior product.

---

## Final Objective

**ForgeSight will demonstrate that AI can understand the relationship between an engineering requirement and a physical manufacturing setup, identify meaningful discrepancies, and produce evidence-backed results that an experienced operator can act upon.**

**Build priority:** Working verification first. Complete documentation second. Presentation excellence third.

**Definition of success:** A functioning, verified, professionally presented ForgeSight product submitted to the Meta Global AI Developer Hackathon.

*ForgeSight | ForgeFront Systems | Wake Industries*  
*Master Build Roadmap, Version 1.0 | October 17, 2026*
