# Maintaining Uplar Efficient Engineering

This repository is the shared source of truth for the skill, not for the business rules of consuming projects.

Read [SKILL.md](SKILL.md), [CONTRIBUTING.md](CONTRIBUTING.md) and the relevant references before editing. Use the skill's own review and anti-loop rules.

- Keep the entry point concise; load reference material only when relevant.
- Base changes on concrete evidence and a generalizable failure mode. Prefer strengthening an existing rule to adding duplicates.
- Record the proposed rule, synthetic reproduction, expected verification, and compatibility impact.
- Keep all examples synthetic. Never publish private repositories, customer data, credentials, internal paths, or operational measurements.
- Preserve the name and relative references of the skill. Keep version metadata and CHANGELOG in sync for published versions.
- Review Markdown links, YAML front matter, contradictions, installation instructions and unintended requirements. Do not claim runtime agent compliance from documentation inspection alone.
- Changes to licensing, project-specific integrations, release tags or external publication require appropriate owner authorization.
- Report the actual diff, checks run, limitations and next steps. No automatic propagation to consuming repositories.
