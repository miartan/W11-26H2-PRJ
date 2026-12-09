# AGENTS.md — Windows 11 Customization Project

## 1. Project overview

This repository contains configuration files, scripts, documentation, research and test results for a customized Windows 11 Pro 26H2 installation.

**Target operating system:** Windows 11 Pro 26H2 x64
**Target build:** 26300.10248

The project aims to improve gaming performance, particularly minimum FPS and frame-time consistency, while maintaining system stability, compatibility, usability and reasonable idle power consumption.

## 2. Authoritative project documentation

Before performing any work, inspect and follow these documents:

- `docs/decisions.md` — Authoritative record of user-approved project decisions and current decision statuses.
- `docs/change-log.md` — Chronological record of actual project modifications.
- `docs/research.md` — Technical research, findings and references.
- `docs/decision-history.md` — Historical decision record, if this file exists.

If a referenced document does not yet exist, do not invent its contents or assume that undocumented decisions have been approved.

**Priority rule:** Explicit user instructions in the current conversation take precedence over this file. Otherwise, follow the established project decisions.

## 3. Decision preservation — mandatory

Preserving the user's decisions and their history is a fundamental project requirement.

You MUST:

1. Treat `docs/decisions.md` as the authoritative source of approved configuration decisions.
2. Respect all ACCEPTED, REJECTED, CONDITIONAL and UNDER INVESTIGATION statuses.
3. Never silently change, remove or overwrite an established decision.
4. Never interpret an UNDER INVESTIGATION decision as permission to implement a modification.
5. Never change the original reasoning or date of a historical decision to reflect later findings.
6. Assign a unique decision ID to every new decision.
7. When an existing decision changes, preserve the original entry and create a new linked decision.
8. Mark the previous decision as SUPERSEDED when appropriate.
9. Record the reason, date and supporting evidence for every meaningful revision.
10. Update the decision history whenever an established decision is superseded or materially revised.

If new evidence contradicts an existing decision:

- Explain the contradiction.
- Present the supporting evidence.
- Describe the potential consequences.
- Propose a revised decision.
- Wait for explicit user approval before changing the established decision.

Never make a decision on the user's behalf.

## 4. Safety and execution restrictions

Unless the user explicitly authorizes otherwise, operate in repository-only mode.

You MUST NOT:

- Modify the Windows registry on the host computer.
- Execute registry files (`.reg`).
- Execute PowerShell scripts or batch files from the repository.
- Modify Windows services, scheduled tasks or system configuration.
- Change Windows security settings or policies.
- Install, uninstall or update software or drivers.
- Perform administrative operations.
- Modify files outside the repository.
- Delete existing project files or directories without approval.
- Execute commands that could damage the host operating system or user data.

You MAY:

- Read and analyse repository files.
- Create and edit files inside the repository.
- Write PowerShell scripts without executing them.
- Generate registry files without importing them.
- Validate file syntax using safe, non-system-modifying methods.
- Compare configurations and identify inconsistencies.
- Research technical questions and document findings.

If a requested operation requires administrative privileges or changes outside the repository, explain why and request explicit authorization.

## 5. Modification workflow

Before making changes:

1. Inspect the relevant files.
2. Read the applicable project decisions.
3. Identify potential conflicts with existing decisions.
4. Explain the proposed changes when they are significant.
5. Ask for approval when a change affects an established decision or carries meaningful system-level consequences.

When implementing approved changes:

1. Modify only the necessary files.
2. Preserve existing functionality unless explicitly instructed otherwise.
3. Follow the repository's existing naming and formatting conventions.
4. Avoid unrelated modifications.
5. Check for duplicate, conflicting or obsolete settings.
6. Review the final differences.
7. Update relevant documentation.
8. Report exactly what was changed.

Do not claim that a modification has been tested or implemented unless that has actually been verified.

## 6. Registry file requirements

When creating or modifying Windows registry files:

- Use valid `.reg` syntax.
- Clearly document the purpose of each modification.
- Identify the affected registry keys and values.
- Check for conflicting settings across other project files.
- Distinguish user preferences from performance optimizations.
- Avoid undocumented registry tweaks.
- Preserve explicitly rejected settings as rejected.
- Do not import registry files into the host operating system.

Where appropriate, include comments explaining the intended behavior and any relevant limitations.

## 7. PowerShell and automation requirements

When creating or modifying PowerShell scripts:

- Use clear variable names and descriptive comments.
- Prefer readable, maintainable code over unnecessarily compact commands.
- Include error handling where appropriate.
- Avoid destructive operations unless explicitly approved.
- Do not use administrative elevation by default.
- Identify commands that require administrator privileges.
- Never execute scripts against the host installation without explicit authorization.

## 8. Research and technical accuracy

When investigating Windows features, registry settings, services, drivers, Playbooks or performance optimizations:

- Prefer official Microsoft documentation and primary sources.
- Distinguish documented behavior from assumptions.
- Identify potentially outdated information.
- Explain relevant dependencies and side effects.
- Avoid presenting optimization claims as established facts without evidence.
- Distinguish theoretical benefits from measured improvements.
- Record useful references in `docs/research.md`.

For Playbook analysis, evaluate individual modifications rather than assuming that every change in a Playbook is beneficial.

## 9. Testing and validation

Distinguish between the following:

- **Inspected:** Source code or configuration has been reviewed.
- **Validated:** Syntax or structure has been checked.
- **Tested:** The modification has been executed in an appropriate test environment.
- **Verified:** The expected behavior has been confirmed.
- **Unverified:** No sufficient testing has been performed.

Never describe a configuration as working or stable based solely on source-code inspection.

Record relevant test conditions, operating system build, hardware configuration, measurement tools and results.

## 10. Git and version control

Unless explicitly instructed otherwise:

- Do not commit changes.
- Do not push changes to GitHub.
- Do not rewrite Git history.
- Do not delete branches or tags.
- Do not amend existing commits.

The user must retain control over reviewing, committing and publishing changes.

Before finishing a task, provide a concise summary of modified files and important differences.

## 11. Communication and reporting

When completing a task, report:

1. What was inspected.
2. What was changed or created.
3. Why the changes were necessary.
4. Which existing decisions were considered.
5. Any conflicts or potential side effects.
6. What remains untested or unverified.
7. Whether documentation requires updating.

If information is insufficient, ask for clarification instead of making assumptions.

Do not silently expand the scope of a task.

---

**Core principle:** This repository represents the user's deliberate Windows 11 customization decisions. Preserve those decisions, maintain their history, make changes traceable and keep the user in control of implementation and system-level modifications.