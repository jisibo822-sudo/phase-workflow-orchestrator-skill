---
name: phase-workflow-orchestrator
description: Coordinate long staged project work with a main orchestration thread, isolated phase subthreads, concise handoff files, PHASE_DONE signals, project-specific core document discovery, validation gates, and anti-bloat rules. Use when a user asks to run, resume, audit, optimize, or create a phased development workflow where each stage must follow repository constraints, produce summaries, and avoid long-context slowdowns.
---

# Phase Workflow Orchestrator

## Purpose

Use this skill to manage long projects through a lean main-thread/subthread workflow. The main thread schedules, reviews, and advances phases; each phase subthread performs only one scoped unit of work, writes a short handoff, validates, and reports back.

This skill is project-agnostic. Do not assume the project has exactly five core documents. Discover or accept the project-specific core document list before creating phase tasks.

## Roles

### Main Thread

The main thread is the project controller.

Responsibilities:
- Discover and read the project-specific core documents.
- Read the current phase state and latest phase handoff file.
- Decide the next small phase.
- Create the phase task card and subthread prompt.
- Avoid direct implementation unless the user explicitly asks to work in the current thread.
- After `PHASE_DONE`, read only the handoff file, relevant diff, and validation output.
- Run or request the project-level validation gate.
- Advance only when the phase is complete, in scope, and verified.

### Phase Subthread

The phase subthread is the work site.

Responsibilities:
- Re-read the project-specific core documents.
- Read the phase task card and only the relevant code or artifacts.
- State what the phase will do, will not do, affected modules, and validation command.
- Implement only the scoped phase.
- Run focused validation where practical.
- Write a concise handoff file.
- Send a structured `PHASE_DONE` signal back to the main thread when the final summary is ready.

## Core Document Discovery

Before planning a phase, identify the core documents for the current project.

Preferred sources, in order:
- Explicit user instruction.
- `AGENTS.md` or similar agent instruction files.
- Project roadmap, constraints, architecture, data model, acceptance, safety, release, or operating documents.
- A current state file such as `CURRENT_PHASE.md`, `当前阶段状态.md`, or an equivalent project-local file.
- README only for locating docs or commands; avoid treating a large README as the only state source when a smaller state file exists.

Record the discovered list in the task card. If the list is ambiguous, ask for confirmation before creating multiple subthreads or changing code.

## Recommended Files

Use project-local files for durable handoff state. Names may be adapted to project conventions.

Suggested files:
- `当前阶段状态.md` or `CURRENT_PHASE.md`: short current state, latest completed phase, next recommendation, validation result, and forbidden out-of-scope work.
- `阶段任务卡/Phase-x.x-task.md` or `phase-cards/phase-x.x.md`: scoped task card for one phase.
- `阶段交接/Phase-x.x-总结.md` or `phase-handoffs/phase-x.x-summary.md`: final handoff from the phase subthread.

Keep these files short. They are state pointers, not exhaustive history archives.

## Main Thread Workflow

1. Discover core documents and validation command.
2. Read the current phase state file if present.
3. Select one small next phase.
4. Create or draft a phase task card with:
   - phase name
   - goal
   - in-scope items
   - out-of-scope items
   - core documents to read
   - relevant code areas to inspect
   - expected validation
   - required handoff file path
   - exact `PHASE_DONE` routing instructions
5. Create or instruct a phase subthread.
6. Wait for `PHASE_DONE`; do not poll frequently.
7. On completion, read only:
   - handoff file
   - changed files or diff
   - validation result
   - current phase state update
8. Run the project-level validation gate.
9. If validation passes and no out-of-scope work occurred, update state and create the next phase task. If not, stop and report the blocker.

## Phase Subthread Workflow

1. Read the task card.
2. Re-read all project-specific core documents listed in the task card.
3. Inspect only the relevant current code or artifacts.
4. Confirm the phase boundary before editing:
   - this phase does
   - this phase does not
   - affected modules
   - validation command
5. Implement narrowly.
6. Run focused validation; run full validation only if the task card requires it or the change is broad.
7. Write the handoff file.
8. Send `PHASE_DONE` only after the handoff file exists and the final summary is complete.

## PHASE_DONE Format

Use this exact structure unless the project defines a stricter one:

```text
PHASE_DONE
phase=<phase name>
thread_id=<current phase thread id or current_phase_thread_id_unavailable>
summary_ready=true
summary_file=<project-relative path>
validation=<command and pass/fail/not_run>
out_of_scope=<false or explanation>
touched_files=<comma-separated project-relative paths>
next_recommendation=<next phase or stop>
signal_sent=<true/false>
```

If a tool is available to message the main thread, send the signal with that tool. If no such tool exists, include the signal in the final response and set `signal_sent=false` or `SIGNAL_NOT_SENT` according to the project protocol.

## Handoff File Template

```markdown
# <Phase Name> Handoff

## Summary
- <what changed>

## Scope Check
- In scope: <yes/no + note>
- Out of scope: <none or details>

## Files Changed
- `<path>`: <short reason>

## Validation
- `<command>`: <passed/failed/not run + reason>

## Risks Or Follow-Ups
- <remaining risk or none>

## Next Recommendation
- <next phase or stop>
```

## Anti-Bloat Rules

- Do not read full subthread history when a handoff file exists.
- Do not paste large logs into phase summaries; reference the command and key result.
- Do not store long-running project state only in chat.
- Do not append large phase histories to README when a small state file is available.
- Prefer focused reads over full-repository scans.
- Use code intelligence or existing indexes when available before manual search.
- Keep each phase small enough to review in one pass.
- Split unrelated domains, roles, integrations, or side-effect boundaries into separate phases.

## Validation Strategy

Use two levels of validation:

- Phase subthread: focused tests, type checks, lint, or build relevant to the change.
- Main thread: project-level gate before advancing, such as `pnpm run check`, `npm test`, `pytest`, `cargo test`, or the command specified by the project.

If validation is too slow, preserve the full gate in the main thread and let subthreads run focused checks first. Never mark a phase complete only because validation was skipped.

## Safety And Scope

Respect the project constraints over this skill. If the project says a phase must not implement a capability, external integration, data write, deployment step, or automatic side effect, the phase subthread must preserve that boundary.

When a user asks to optimize the workflow itself, change the workflow documents or skill first, then resume project implementation in a separate phase.

