# FractiSI · 2027 coordination

FractiSI continues the prior FractiAI research ecosystem, with an emphasis on shared-world models, provenance, responsible multi-agent computation, transparent experimentation, and compositional intelligence across scales. This is the public coordination entrypoint for Daniel and Pru and for collaborators. It is not a legal entity or a claim of achieved superintelligence.

## Navigate

| Repository | Responsibility |
| --- | --- |
| [site-public](https://github.com/FractiSI/site-public) | Public website source and historical index |
| [FractiSI.com](https://fractisi.com) | Public research presence |
| [.github](https://github.com/FractiSI/.github) | GitHub organization profile and shared community guidance |
| [fractiai-archive](https://github.com/FractiSI/fractiai-archive) | Private archival control ledger and mirror tooling (owner access) |
| [FractiAI](https://github.com/FractiAI) | Original historical source, kept unchanged |

## Long-horizon execution

Start with [the dispatch playbook](DISPATCH.md) and [agent instructions](AGENTS.md). Use the repository’s shared work-order template for public tasks; maintain non-public work in access-controlled repositories.

Use [Issues](https://github.com/FractiSI/FractiSI/issues) as the durable work queue. One issue per outcome; use child issues for independent implementation, evaluation, documentation or review. Link relevant repositories rather than duplicating work.

| State | Evidence required |
| --- | --- |
| Proposed | Research question, rationale, and scope |
| Ready | Explicit deliverables, target repos, constraints, acceptance tests |
| In progress | Named owner, branch/worktree, progress log, next step |
| Review | PR or artifact; test results and limitations |
| Done | Verified acceptance evidence and durable handoff |
| Blocked | Specific reason, dependency, and recovery action |

### Work-order template

- **Outcome:** What should exist or be demonstrably true?
- **Scope:** Repositories, paths, non-goals, and permissions.
- **Context:** Prior studies, source links, definitions, assumptions.
- **Acceptance:** Reproducible tests and specific observable evidence.
- **Risk:** Security, privacy, licensing, claims, costs, dependencies.
- **Plan:** Ordered milestones with verification checkpoints.
- **Handoff:** Branch or PR, commands, results, unresolved questions, next action.

### Working agreements

- Use independent branches and small reviewable commits; no force pushes or history rewriting.
- Keep original FractiAI references and license terms intact; do not modify upstream as part of preservation.
- Separate hypothesis, simulation, fixture results, independent validation and production readiness in every claim.
- Do not publish secrets, personally identifying data, or unreviewed internal content in this public repository. Keep sensitive task details private.
- Prefer reproducible environments and verifiable measurements. Cite exact commit IDs, datasets, seeds and baseline definitions.
- Escalate destructive changes, access grants, spending and security exceptions to a human owner.
- Use archive inventory and verification ledger instead of declaring a mirror complete without branch/tag reconciliation.

## Contacts

Research: [research@fractisi.com](mailto:research@fractisi.com) · General: [contact@fractisi.com](mailto:contact@fractisi.com)
