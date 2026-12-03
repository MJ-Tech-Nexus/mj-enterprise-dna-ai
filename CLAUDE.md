# CLAUDE.md: MJ Enterprise DNA AI (public skills distribution)

This file guides Claude Code when it is working **inside this repository**, for example while maintaining the skills. Plugin users get the same rules from each skill's own `SKILL.md`. Claude Code does not load this file as plugin context.

@AGENTS.md

## Claude Code specifics

- Test changes locally without installing: `claude --plugin-dir .`, then invoke a skill as `/mj-enterprise-dna-ai:<skill-name>`.
- Validate the manifests and skills with `claude plugin validate .` before proposing changes.
- Use the synthetic sample in `examples/sample-inputs/` for tests, and write test workspaces outside the repository.
- Do not commit or push unless the maintainer asks.
