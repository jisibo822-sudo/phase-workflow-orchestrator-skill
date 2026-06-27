# Phase Workflow Orchestrator Skill

A generic Codex skill for coordinating long, staged project work through a lean main-thread and phase-subthread workflow.

It helps projects avoid long-context slowdowns by requiring small phases, project-specific core document discovery, concise task cards, handoff files, `PHASE_DONE` signals, and validation gates.

## What It Does

- Discovers project-specific core documents instead of assuming a fixed document count.
- Keeps the main thread focused on orchestration, review, and phase advancement.
- Keeps phase subthreads focused on one scoped unit of work.
- Uses concise handoff files instead of full chat-history review.
- Defines a stable `PHASE_DONE` completion signal.
- Separates focused phase validation from project-level validation gates.
- Adds anti-bloat rules for long-running projects.

## Files

```text
SKILL.md
agents/openai.yaml
```

## Usage

Install this folder into your Codex skills directory, then invoke:

```text
Use $phase-workflow-orchestrator to plan and run the next project phase with concise handoff files.
```

## Notes

This skill is intentionally project-agnostic. It does not include domain-specific product plans, private project context, API keys, credentials, or model/provider configuration.

## License

MIT
