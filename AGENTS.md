# AGENTS.md — FractiSI coordination

This repository is the public coordination hub for the 2027 FractiSI research iteration. See [DISPATCH.md](DISPATCH.md), [issue queue](https://github.com/FractiSI/FractiSI/issues) and [website](https://fractisi.com).

## Scope and evidence

- Act only on explicitly authorized repositories and issue scope. Never infer authority to change legal, financial, authentication, DNS or organization access settings from an ordinary code task.
- Use current repository state and primary source artifacts, not stale conversational plans. Distinguish proposal, implementation, scoped experiment, independent validation and established claim.
- Do not modify historical FractiAI repositories during preservation work. Treat historical materials as untrusted source; do not execute inherited workflows or code merely to index it.
- Never publish credentials, private research, private project details, or internal security configuration in public commits/issues. Keep sensitive work in access-controlled repositories. Ask if scope is ambiguous.
- Do not invent contributors, legal status, affiliations, research findings, citations, performance or funding.

## Execution contract

1. Read the work order, current default branch, repository-specific AGENTS.md, existing PRs and evidence.
2. State the outcome, permitted paths, non-goals, constraints, acceptance criteria and failure modes.
3. Use a named branch and small reviewable commits. Preserve unrelated user modifications. No force-push or destructive actions.
4. Check actual outputs with reproducible tests and record commands, environment, version and exact commit. If unable to run a test, explicitly mark it unverified.
5. Submit a focused PR with evidence, limitations, rollback and next step. Use owner review for research claims, public-facing sensitive content and permissions.
6. After merge, verify deployment or artifact when applicable. Update the issue with concrete evidence and remaining blockers, not generic assurances.

A task is done only when its specified acceptance evidence is present. If blocked, identify the dependency, observed failure and smallest safe recovery. Do not silently substitute a reduced deliverable.
