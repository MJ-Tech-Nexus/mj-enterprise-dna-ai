# Compatibility and verification record

Verified on Windows 11 on 2026-12-03, using the synthetic sample in `examples/sample-inputs/`.

## Hosts

| Check | Host and version | Result |
|---|---|---|
| `claude plugin validate .` | Claude Code 2.1.335 | Pass: 0 errors. Plugin and marketplace manifests are valid, and 14 skills are detected. |
| `claude plugin validate . --strict --profile directory` | Claude Code 2.1.335 | 2 advisory warnings: no plugin icon; `CLAUDE.md` at the root is not loaded as plugin context. It is intentional, as contributor guidance. |
| `claude plugin marketplace add <local path>` + `claude plugin install mj-enterprise-dna-ai@mj-enterprise-dna-ai` | Claude Code 2.1.335, isolated config | Pass. `claude plugin details` lists 14 skills. |
| Skill invocation `mj-enterprise-dna-ai:mj-dna` (headless `claude -p --plugin-dir`) | Claude Code 2.1.335 | Pass. The first run named relationship endpoints `from` and `to`; the `mj-dna` data contract was added to fix this. On re-test: 15 of 15 quotes verbatim, 43 elements, 48 relationships, all references resolve, all items `review: pending`, UTF-8 without BOM. |
| `codex plugin marketplace add <local path>` + `codex plugin add mj-enterprise-dna-ai@mj-enterprise-dna-ai` | Codex CLI 0.173.0, isolated `CODEX_HOME` | Pass. Plugin cached at version 0.2.0. |
| Skill invocation `$mj-ingest` + `$mj-discover` (`codex exec`, repo-scoped `.agents/skills`) | Codex CLI 0.173.0 | Pass. 12 of 12 quotes verbatim, 31 elements, 22 relationships, all references resolve, all items `review: pending`. The first run wrote JSON with a UTF-8 BOM; the no-BOM rule was added, and a targeted re-test of `$mj-ingest` produced BOM-free JSON that parses strictly, with 12 of 12 quotes verbatim. |
| `claude plugin marketplace add MJ-Tech-Nexus/mj-enterprise-dna-ai` + `claude plugin install mj-enterprise-dna-ai@mj-enterprise-dna-ai` | Claude Code 2.1.335, isolated config | Pass. Installed from the public GitHub repository, 0.2.0, 14 skills. |
| `codex plugin marketplace add MJ-Tech-Nexus/mj-enterprise-dna-ai` + `codex plugin add mj-enterprise-dna-ai@mj-enterprise-dna-ai` | Codex CLI 0.173.0, isolated `CODEX_HOME` | Pass. Installed from the public GitHub repository, 0.2.0, 14 skills. |

## Diagram formats

| Format | Verification |
|---|---|
| draw.io XML, BPMN 2.0 XML with DI, ArchiMate exchange XML | Templates are well-formed XML (.NET XML parser). IDs are unique, and every edge, lane, DI and view reference resolves. Not validated against the official XSDs, and not opened in the target tools. |
| Mermaid, PlantUML (UML and C4), Structurizr DSL | Checked by inspection only. Not rendered. |
| Microsoft Visio (`.vsdx`) | Not generated. The routes via draw.io's VSDX export or SVG import are unverified. |
