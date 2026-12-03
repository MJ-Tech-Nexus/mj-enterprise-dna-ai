# Changelog

## 0.2.0: skills-only public edition (development pre-release)

- All 14 skills were rewritten as self-contained Agent Skills, with inputs, procedure, output schema, validation rules, expected output, security controls and an example.
- The dependency on any CLI, Python package or private engine was removed. The skills run on host file reading and writing only.
- Added a vendor-neutral data contract (`docs/evidence-model.md`) and diagram templates for Mermaid, PlantUML (UML and C4), draw.io, BPMN 2.0, ArchiMate exchange XML and Structurizr DSL.
- Added transformation-intelligence output to `mj-dna`, plus rationalization and transformation signals in the capability and application skills.
- Updated the Claude Code and Codex plugin and marketplace manifests.
- Added a synthetic example input and a verification record (`docs/compatibility.md`).
