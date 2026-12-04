# Maintaining Uplar Efficient Engineering

This repository is the shared source of truth for the skill, not for the business rules of consuming projects.

Read [SKILL.md](SKILL.md), [CONTRIBUTING.md](CONTRIBUTING.md) and the relevant references before editing. Use the skill's own review and anti-loop rules.

- Keep the entry point concise; load reference material only when relevant.
- Base changes on concrete evidence and a generalizable failure mode. Prefer strengthening an existing rule to adding duplicates.
- Record the proposed rule, synthetic reproduction, expected verification, and compatibility impact.
- Keep all examples synthetic and domain-neutral. The skill is an independent public project: do not identify, link to, describe, or disclose consuming products, private repositories, internal architecture, business rules, customer data, operational measurements, credentials, internal paths, screenshots, or infrastructure. The skill name is branding only. Review public documentation, examples, links, metadata, issues, and commit messages for unintended disclosures before publishing.
- Preserve the name and relative references of the skill. Keep version metadata and CHANGELOG in sync for published versions.
- Review Markdown links, YAML front matter, contradictions, installation instructions and unintended requirements. For anti-loop changes, update and use [evaluation scenarios](evals/anti-loop-cases.md); record actual agent runs and compare false stops as well as missed loops. If a harness is unavailable, label evaluations as not run. Do not claim runtime agent compliance from documentation inspection alone.
- Changes to licensing, project-specific integrations, release tags or external publication require appropriate owner authorization.
- Report the actual diff, checks run, limitations and next steps. No automatic propagation to consuming repositories.
