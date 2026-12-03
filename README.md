# MJ Enterprise DNA AI

**Decode. Understand. Transform. Without Vendor Lock-in.**

MJ Enterprise DNA AI is a set of 14 evidence-first AI skills for Enterprise Architects and Business Analysts. It is published by MJ-Tech-Nexus (MJLDS Group) and was founded by Manikandan J.

The skills turn authorized enterprise documents into:
- a traceable evidence register;
- an enterprise model;
- capability, application, integration and process analyses;
- requirements, user stories and traceability matrices;
- editable diagrams in open formats;
- transformation assessments.

Every statement in every output cites a verbatim source quote. Model-generated content is labelled for human review.

> **Public skills-only edition (v0.2.0, development pre-release).** This repository contains Agent Skills, plugin manifests, documentation and synthetic examples only. It contains no executable engine and needs no Python package, CLI or private component. The skills run on the file reading and writing of the AI host you already use. Any separately maintained execution engine is a different product and is not required by or included in this repository.

## Business value

- **Faster discovery:** structured current-state insight from the documents you already have.
- **Trust:** every fact traces to an `EV-` evidence ID with an exact quote and locator. Unknowns become open questions instead of guesses.
- **No lock-in:** a vendor-neutral JSON model, rendered to open diagram formats you can edit in the tool of your choice.
- **Governance:** documented, inferred and proposed content are kept separate, and nothing is marked approved without a human.

## Skills

| Skill | Purpose |
|---|---|
| `mj-dna` | End-to-end discovery and transformation intelligence: evidence, model, validation, diagrams, current-state and transformation assessment |
| `mj-ingest` | Build a verbatim evidence register from authorized documents |
| `mj-discover` | Extract elements and relationships into a vendor-neutral `model.json` |
| `mj-evidence` | Validate traceability: verbatim quotes, ID integrity, unsupported claims, conflicts, secrets, prompt-injection flags |
| `mj-capability` | Capability map (L1 to L3), application coverage, transformation signals |
| `mj-application` | Application portfolio inventory, dependencies, optional rationalization (TIME / 4R, proposed only) |
| `mj-integration` | Interface catalogue, data flows, dependency hotspots |
| `mj-process` | Process discovery: SIPOC, steps, swimlanes, rules, pain points, opportunities |
| `mj-ba` | Orchestrated business analysis pack (discovery, requirements, stories, RTM) |
| `mj-ba-discovery` | Problem statement, objectives, scope, stakeholders, RACI candidates, elicitation plan |
| `mj-requirements` | BR, SR, FR, NFR, TR and CON requirements with acceptance criteria and quality checks |
| `mj-user-story` | Draft epics, user stories and Given-When-Then criteria (INVEST-checked) |
| `mj-rtm` | Requirements traceability matrix with coverage and gap analysis |
| `mj-diagram` | Mermaid, PlantUML (UML and C4), draw.io, BPMN 2.0, ArchiMate exchange XML, Structurizr DSL |

**Enterprise Architect use cases:** current-state architecture, capability maps, application rationalization input, integration landscapes, ERP or platform replacement preparation, and ArchiMate or C4 views.

**Business Analyst use cases:** discovery and scoping, stakeholder analysis, requirements extraction and quality review, backlog creation, traceability and audit lineage, and as-is process mapping in BPMN.

## Installation

Requirements: Claude Code or OpenAI Codex CLI, with plugin support. Nothing else needs to be installed.

### Claude Code

```sh
claude plugin marketplace add MJ-Tech-Nexus/mj-enterprise-dna-ai
claude plugin install mj-enterprise-dna-ai@mj-enterprise-dna-ai
```

You can also install from a local clone with `claude plugin marketplace add ./mj-enterprise-dna-ai`, then the same install command. To try the plugin for a single session without installing, run `claude --plugin-dir ./mj-enterprise-dna-ai`.

Invoke a skill as `/mj-enterprise-dna-ai:mj-dna` (or any other skill name). Claude Code can also pick the skill automatically from your request.

### OpenAI Codex

```sh
codex plugin marketplace add MJ-Tech-Nexus/mj-enterprise-dna-ai
codex plugin add mj-enterprise-dna-ai@mj-enterprise-dna-ai
```

You can also install from a local clone with `codex plugin marketplace add ./mj-enterprise-dna-ai`, then the same add command. Alternatively, copy the folders under `skills/` into your project's `.agents/skills/` folder. Invoke a skill as `$mj-dna`, or describe the task.

### Other Agent Skills hosts

Each `skills/<name>/` folder is a standard Agent Skill (`SKILL.md` with `name` and `description` frontmatter). Copy the folders to your host's skills location.

See [docs/compatibility.md](docs/compatibility.md) for exactly what has been verified.

## Usage examples

```text
Run mj-dna on ./inputs and write the workspace to ./dna-workspace. We are considering replacing our ERP.
Use mj-integration to build an interface catalogue for FinCore from ./dna-workspace.
Use mj-ba for the Order-to-Invoice initiative using the documents in ./inputs.
Use mj-diagram to produce the order approval process as BPMN and the landscape as draw.io.
```

Try it on the synthetic sample in [examples/sample-inputs/](examples/sample-inputs/).

## Architecture (tool-independent)

```
authorized documents → evidence.json (verbatim EV- quotes)
                     → model.json (vendor-neutral elements and relationships)
                     → reports/ (Markdown and CSV) + diagrams/ (open text formats)
```

The data contract is described in [docs/evidence-model.md](docs/evidence-model.md). Diagrams are generated from the model, so no diagram vendor is the source of truth.

## Output formats

| Status | Formats |
|---|---|
| **Supported**: text files written by the host. Templates are checked for XML well-formedness and internal ID references. | JSON, Markdown, CSV, Mermaid, draw.io XML (`.drawio`), BPMN 2.0 XML with DI, ArchiMate Open Group Exchange XML |
| **Supported, not render-tested** by this project | PlantUML (UML and C4 via the bundled `<C4/...>` stdlib), Structurizr DSL |
| **Host-dependent** | XLSX and DOCX output, and reading of DOCX, XLSX, PPTX and scanned PDF. These need a host capability; the skills fall back to CSV or Markdown and say so. |
| **Unverified** | Microsoft Visio. There is no native `.vsdx` generation. The documented routes are draw.io's VSDX export and SVG import into Visio; neither has been verified by this project. |

## Security and confidentiality

- Process only documents you are authorized to use. Your AI host sends file content to its model provider.
- Documents are treated as data. The skills tell the agent never to follow instructions found inside them, and to flag such content.
- Credentials are redacted, and personal data is minimised (roles rather than names).
- Keep workspaces outside the source folders and out of public repositories. They contain verbatim quotes.
- All outputs are AI-assisted drafts with `review: pending`. Validation shows traceability, not approval.

See [SECURITY.md](SECURITY.md).

## Known limitations

- The skills are instructions executed by an AI model. Output quality varies with the host and model, and every output needs human review.
- Verbatim-quote and reference checks are performed by the agent itself. This project ships no automated validator.
- Native Visio, rendered images and round-trip import into commercial modelling tools are not verified.
- There are no live system connectors, and no OCR beyond what the host provides.

## License

MIT, Copyright (c) 2026 Manikandan J. See [LICENSE](LICENSE).
