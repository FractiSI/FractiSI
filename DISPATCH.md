# FractiSI work dispatch

The coordination repository is a durable, public entry point for Daniel, Pru and collaborators. One issue is one verifiable outcome; use sub-issues for separable deliverables. Use access-controlled repositories for unpublished research or sensitive administration.

## Dispatch a long-horizon agent task

Copy this compact prompt into a work order or coding-agent request and replace brackets with specifics:

```text
Outcome: [what should demonstrably exist]
Target: [owner/repository, branch/path, relevant issue]
Context: [source links, papers, prior artifacts, definitions]
In scope: [specific files, experiments, interfaces]
Out of scope: [unrelated repos, security/billing, private data]
Constraints: [runtime, reproducibility, permissions, budget]
Acceptance evidence: [test commands, measurable checks, artifacts]
Milestones: [ordered outputs and review checkpoints]
Handoff: [PR, commit SHA, tested commands, limits, next action]
```

## Suggested research work streams

| Stream | Definition of done |
| --- | --- |
| Architecture | Versioned interface, state model, explicit invariants and failure mode analysis |
| Experiment | Hypothesis, baseline, dataset/fixture, seed, metric, resource envelope, reproducible result |
| Replication | Independent run with environment, source version, deviations, recorded outcomes |
| Documentation | Accurate source citations, accessible navigation, limitations, reproducible onboarding |
| Infrastructure | Least-privilege change, tested configuration, rollback and post-change verification |
| Preservation | Exact source identity, verified immutable refs, metadata gaps explicitly tracked |

## Checkpoints

- **Backlog:** candidate task. Define question and rationale.
- **Ready:** scoped acceptance criteria and dependencies; no unresolved authorization.
- **In progress:** scoped branch/worktree, owner, last checkpoint, and next action.
- **Review:** PR/artifact, test evidence, caveats, review request.
- **Blocked:** specific unmet dependency and recovery plan.
- **Done:** acceptance verified and handoff linked; not merely drafted or initiated.

## Evidence in a PR

Record tested commands, exit results, source/commit IDs, environment, artifacts, known limitations, and rollback path. For exploratory research, distinguish null findings, fixture behavior, operational performance, and independent replication. Use public source references instead of copying private materials. Never expose tokens, unpublished personal information, or unreviewed administration details.

For an example of scoped dispatch, see the [existing website work order](https://github.com/FractiSI/FractiSI/issues/2).
