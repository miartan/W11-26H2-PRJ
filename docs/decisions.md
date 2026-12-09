# Windows 11 Customization — Project Decisions

**Document purpose:** Authoritative record of user-approved configuration decisions and their history.

**Operating system:** Windows 11 Pro 26H2 x64
**Target build:** 26300.10248
**Last reviewed:** 2026-12-09

---

## 1. Purpose and authority

This document records the user's established decisions concerning the Windows 11 customization project.

It is the authoritative reference for Codex and other AI-assisted work when determining:
- Which configurations have been approved.
- Which modifications have been rejected.
- Which topics remain under investigation.
- Why particular decisions were made.
- Whether an earlier decision has subsequently been revised.

The document describes the intended configuration, not necessarily the current state of the installed operating system. Actual implementation and test results must be recorded separately.

**An existing decision must never be silently changed, removed or rewritten.**

## 2. Project principles

- Preserve system stability, compatibility and normal Windows functionality wherever possible.
- Prioritize measurable gaming performance, particularly minimum FPS and frame-time consistency.
- Avoid optimizations based solely on generic claims or outdated Windows tuning advice.
- Consider idle power consumption, background activity and everyday usability.
- Prefer reversible changes and maintain a record of modifications.
- Do not assume that disabling a Windows feature improves performance.
- Distinguish measured results from theoretical benefits.
- Evaluate modifications against the actual target hardware and operating system.

## 3. Hardware baseline

| Component | Configuration |
|---|---|
| Motherboard | ASUS PRIME Z690-A |
| CPU | Intel Core i7-13700KF |
| GPU | NVIDIA GeForce RTX 4080 |
| Display | 3440 × 1440, 175 Hz OLED |

This hardware configuration is the reference platform for performance testing unless a test explicitly specifies otherwise.

## 4. Installation decisions

Record approved decisions concerning:

- Windows installation media and ISO customization.
- Unattended installation configuration.
- Partition layout and filesystem.
- Driver integration.
- Windows components and optional features.
- Installation scripts and automation.

Record deviations from the target Windows build explicitly.

## 5. Registry decisions

Each registry modification must have:

- Unique decision ID.
- Setting name and registry location.
- Current decision status.
- Intended behavior.
- Reason for the decision.
- Testing evidence, if available.
- Known side effects or dependencies.
- Date of the original decision.
- Reference to any superseding decision, if applicable.

Do not combine independent registry decisions into a single entry when they can be evaluated separately.

## 6. Windows features and services

Record decisions about:

- Windows services.
- Scheduled tasks.
- Background applications.
- Windows security features.
- Notifications and user-interface functionality.
- Power management.
- Windows Update and maintenance behavior.

Distinguish between disabling a feature, changing its configuration and leaving it at its Windows default.

## 7. Playbook decisions

Record findings and decisions concerning:

- AtlasOS
- ReviOS
- FSOS-X
- NOVA
- Other evaluated Playbooks.

Do not automatically accept a Playbook modification simply because it is included in a popular optimization package.

Where possible, document individual modifications rather than approving or rejecting an entire Playbook as one unit.

## 8. Performance evaluation

Primary evaluation criteria:

1. Gaming performance and minimum FPS.
2. Frame-time consistency and stuttering.
3. CPU/GPU utilization and temperatures.
4. Idle and light-load power consumption.
5. System stability.
6. Compatibility and everyday usability.

Record test conditions, software versions, measurement tools and relevant hardware settings.

Distinguish repeatable results from isolated observations.

## 9. Decision status definitions

Every decision must use one of the following statuses:

- **ACCEPTED:** Explicitly approved for implementation.
- **REJECTED:** Explicitly declined.
- **UNDER INVESTIGATION:** Research or testing is incomplete.
- **CONDITIONAL:** Approved only under documented conditions.
- **SUPERSEDED:** Replaced by a newer decision. Retained for historical reference.

A decision must not be treated as approved merely because it has been discussed or tested.

## 10. Decision history and change preservation

This section establishes mandatory rules for maintaining the integrity of project decisions.

### 10.1 Unique decision identifiers

Assign every decision a unique, permanent identifier.

Suggested format:

- `DEC-REG-001` — Registry decisions.
- `DEC-PWR-001` — Power management decisions.
- `DEC-SVC-001` — Windows services decisions.
- `DEC-INS-001` — Installation decisions.
- `DEC-PLY-001` — Playbook decisions.
- `DEC-SEC-001` — Security decisions.

Never reuse an identifier, even if a decision is rejected or superseded.

### 10.2 Never overwrite previous decisions

When a decision changes:

- Do not delete the original entry.
- Do not rewrite its original reasoning to reflect the new conclusion.
- Change its status to SUPERSEDED, where appropriate.
- Preserve its original date, rationale and supporting evidence.
- Create a new decision with a new identifier.
- Link the old and new decisions using their identifiers.

The historical record must make it possible to reconstruct what was decided at any point in the project.

### 10.3 Record every meaningful revision

A change to an existing decision must document:

- Date of revision.
- Previous decision ID.
- New decision ID.
- Previous status and new status.
- Reason for reconsideration.
- New evidence or test results.
- Whether implementation is required.

A change in status must not erase the previous status or its rationale.

### 10.4 Example of a superseded decision

**Original decision:**

- ID: `DEC-SVC-001`
- Subject: Windows SysMain service.
- Status: REJECTED (disabling SysMain).
- Decision: Keep SysMain enabled.
- Reason: No sufficiently convincing performance benefit from disabling it.
- Date: 2026-12-09.

**Later revision:**

- ID: `DEC-SVC-002`
- Subject: Windows SysMain service.
- Status: UNDER INVESTIGATION.
- Previous decision: `DEC-SVC-001`.
- Reason: New testing evidence justifies reconsidering the original decision.
- Date: To be recorded when created.

The original entry remains intact. If the new investigation produces a final decision, its status is updated or another decision is created as appropriate.

### 10.5 Chronological history

Maintain a chronological record of decision changes.

The history should include:
- Date.
- Decision ID.
- Description of the change.
- Previous decision ID, if applicable.
- Reason for the change.

The history may be maintained in this document or in a separate `docs/decision-history.md` file if it becomes too extensive.

If a separate file is introduced, this document remains the authoritative source for current decision statuses.

## 11. Rules for AI-assisted modifications

Codex and other AI assistants must follow these rules:

1. Treat this document as the authoritative source of user-approved decisions.
2. Never silently change an ACCEPTED, REJECTED or CONDITIONAL decision.
3. Never interpret an UNDER INVESTIGATION decision as permission to implement a modification.
4. Never delete or overwrite historical decisions.
5. Never change a decision's original rationale or date to reflect later findings.
6. Request explicit user approval before changing established decisions.
7. When new evidence contradicts an existing decision, present the evidence and propose a revision rather than applying it.
8. Assign a new unique ID to every new decision.
9. Update the decision history whenever an existing decision is superseded or materially revised.
10. Keep this document synchronized with approved project changes.
11. Do not claim that a modification has been implemented unless implementation has actually been verified.
12. Never execute registry files or system-modifying scripts on the host Windows installation without explicit authorization.

## 12. Related project documentation

The following documents should complement this file:

- `docs/change-log.md` — Chronological record of actual project modifications and implementation changes.
- `docs/decision-history.md` — Optional separate historical decision record if Section 10 becomes too extensive.
- `docs/research.md` — Technical research, findings, references and comparisons.
- `tests/results/` — Benchmark results, test conditions and validation evidence.

**Important distinction:**

- `decisions.md` records what the user has decided.
- `decision-history.md` records how those decisions evolved.
- `change-log.md` records what was actually changed.
- `research.md` records what was investigated and discovered.

These documents must not be treated as interchangeable.

---

**Document maintenance rule:** Preserve the complete decision history. Historical entries may be corrected only to fix demonstrable factual or clerical errors, and such corrections must themselves be documented. Never silently rewrite project history.