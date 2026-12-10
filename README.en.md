# Uplar Efficient Engineering

**Build less. Verify more. Scale with evidence.**

[Português](README.md) · [Skill](SKILL.md) · [Changelog](CHANGELOG.md)

An engineering skill for AI coding agents and human reviewers. It combines measurable efficiency, maintainable architecture, root-cause debugging and regression protection across software stacks.

## Core principles

- Keep a single authoritative implementation of business rules.
- Measure workload and resource use before optimizing; eliminate avoidable requests before batching or caching; verify scaling with representative volumes.
- Preserve correctness, security, compatibility and approved user experience.
- Freeze speculative edits after two consecutive failed corrections without new causal evidence; after three failed corrections in total, require diagnostic review and explicitly renewed bounded budget. Detect repeated actions and oscillation without penalizing productive diagnostics.
- Review actual diffs and independent acceptance criteria, not only passing tests or agent summaries.

## Installation

Clone a known revision and copy SKILL.md and the references and evals directories into a folder called uplar-efficient-engineering under your agent's supported skills directory. For a project using .agents/skills, see the [installation commands](README.md#instalação). Record the installed commit and review updates before applying them.

Add a project instruction asking agents to apply this skill to executable changes and technical reviews while respecting project-specific contracts. Automatic discovery depends on the agent; this is textual guidance, not an enforcement engine.

## Documentation

- [Skill](SKILL.md): essential instructions.
- [Engineering checks](references/engineering-checks.md): technical patterns and acceptance evidence.
- [Request efficiency](references/request-efficiency.md): local interactions, request budgets, safe HTTP caching and verification.
- [Anti-loop](references/anti-loop.md): diagnosis, failure fingerprints, bounded correction, verification and handoff.
- [Evaluation scenarios](evals/anti-loop-cases.md): synthetic tests of compliance and false stoppage; model runs pending.
- [Synthetic review example](examples/review-example.md): N+1.
- [Contributing](CONTRIBUTING.md): evidence-based evolution.

Maintained by [ymuft](https://github.com/ymuft). A public reuse license has not yet been selected by the owner. Public visibility alone does not grant an open-source license.
