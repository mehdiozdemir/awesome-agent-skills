---
name: ax-workflow-reconstructor
description: Reconstructs how coding-agent work shipped using a local ax/axctl graph. Use when ax is installed and indexed to trace sessions, commits, tool calls, skills, and subagent activity behind a change, retrospective, or incident.
---

# Ax Workflow Reconstructor Skill

This skill helps trace how shipped work happened using a local [ax](https://github.com/Necmttn/ax) graph. Use it when the user wants the evidence behind a change: the sessions involved, nearby commits, tool calls, skills, subagents, failures, and follow-up repairs.

## Prerequisites

- `ax` / `axctl` installed and available locally
- SurrealDB running with ax data ingested
- The relevant project has already been indexed by ax

If those prerequisites are missing, explain the blocker instead of inventing a workflow history.

## Process

### 1. Scope the investigation

Identify the artifact to reconstruct:

- commit SHA, branch, or PR
- date range
- project path
- session ID
- user-visible feature or bugfix

### 2. Query the local ax graph

Use the narrowest command that matches the question:

```bash
ax sessions here --days=14
ax sessions near <sha>
ax sessions around <date> --project=<path>
ax sessions show <id> --all
ax recall "<query>" --scope=here
```

Prefer project-scoped queries when working inside a repository.

### 3. Build the evidence trail

Capture concrete evidence before summarizing:

- session IDs and timestamps
- commits and changed files
- tools or skills used
- subagent dispatches
- failed checks and later fixes
- decisions that changed the direction of the work

### 4. Write the reconstruction

Keep the writeup factual and traceable:

- start with what shipped
- show the sequence of work
- call out the decisive moments
- include evidence references
- separate confirmed facts from inference

## Output Format

```markdown
# Workflow Reconstruction

## Artifact
[Commit, PR, branch, feature, or incident]

## Timeline
- [timestamp/session] What happened, with evidence

## Key Decisions
- Decision: ...
- Evidence: ...

## Verification
- Checks run:
- Failures repaired:

## Open Questions
- ...
```

## Quality Checklist

- [ ] Prerequisites were checked
- [ ] Claims are tied to ax evidence
- [ ] Session IDs, commits, or dates are included
- [ ] Inferences are labeled clearly
- [ ] The summary is short enough to review
