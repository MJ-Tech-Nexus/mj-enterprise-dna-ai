---
name: mj-diagram
description: Generate editable, evidence-traceable architecture and process diagrams from an enterprise model or documents in vendor-neutral text formats - Mermaid, PlantUML (UML and C4), draw.io/diagrams.net XML, BPMN 2.0 XML, ArchiMate Open Exchange XML and Structurizr DSL - with documented routes to Microsoft Visio. Use when the user asks for an architecture diagram, landscape, context/container diagram, capability map, process flow, swimlane, BPMN, UML, C4, ArchiMate, draw.io or Visio output.
license: MIT
---

# mj-diagram: Evidence-traceable diagrams in open formats

Render the enterprise model as diagram **source files** that the user can open and edit in standard tools. Every node and edge carries its model ID, so a reviewer can trace it back to evidence. The skill writes text files only. Rendering to images and opening the files in a desktop tool depend on the user's tools, so report them as unverified unless they were actually performed.

The detailed, copy-ready templates for each format are in [references/formats.md](references/formats.md). Read that file before writing any format other than Mermaid.

## Inputs

| Input | Required | Notes |
|---|---|---|
| `model.json`, or elements from documents | Yes | If there is no model, extract the elements and relationships with evidence first (see "Evidence rules"). |
| View type | Yes | See the view catalogue below. Ask only if it is unclear. |
| Formats | No | Default is Mermaid plus draw.io. |
| Scope filter | No | For example one process, one application and its neighbours, or one capability branch. |
| Include proposed items? | No | Default is yes, drawn dashed and labelled. |

## Evidence rules

- Draw only elements and relationships from the model or evidence. Never add "typical" systems, actors or flows for completeness.
- Show `inferred` and `proposed` items in a distinct style: dashed edges or borders plus a "(proposed)" or "(inferred)" label.
- Each node and edge carries the model ID (`APP-0001`, `REL-0003`) and, where the format allows, the evidence IDs as metadata.
- If there is no model, create `evidence.json` and a minimal `model.json` first. Each evidence record needs `id`, `source_id`, `locator`, a verbatim `quote` and `tags`.

## View catalogue

| View | Best formats | Model content |
|---|---|---|
| Application landscape or integration view | Mermaid flowchart, draw.io, ArchiMate (Application Cooperation), C4 System Context | APP, INT and `integrates_with` |
| C4 System Context and Container | PlantUML with the C4 stdlib, Structurizr DSL, Mermaid C4 (experimental in Mermaid) | APP, ACT and integrations |
| Capability map | draw.io (nested containers), ArchiMate (Capability), Mermaid mindmap | CAP and `decomposes`, optional application overlay |
| Process flow or swimlane | BPMN 2.0 XML, Mermaid flowchart with subgraph lanes, PlantUML activity with swimlanes, draw.io | PRC, STP, ACT, `flows_to` and decisions |
| Sequence of an interaction | Mermaid sequenceDiagram, PlantUML sequence (UML) | Steps or interfaces in time order |
| Data model or data flow | Mermaid erDiagram or classDiagram, PlantUML class (UML) | DAT and `reads`/`writes` |
| Deployment or technology | PlantUML deployment (UML), ArchiMate Technology, draw.io | APP and TEC with `runs_on` |
| Motivation (stakeholders, goals) | ArchiMate Motivation, Mermaid flowchart | STK, OBJ and REQ |

## Procedure

1. **Select** the view and scope, and list the model items that will be drawn. If there are more than about 40 nodes, propose splitting into several views.
2. **Map to notation.** Use the mapping tables in `references/formats.md`, for example APP to ArchiMate `ApplicationComponent`, STP to BPMN `task`, and decision to `exclusiveGateway`. Never use a notation element whose semantics contradict the model. If no correct mapping exists, say so.
3. **Write the files** to `diagrams/<view>-<scope>.<ext>`: `.mmd` (Mermaid), `.puml` (PlantUML), `.drawio` (draw.io XML, uncompressed), `.bpmn` (BPMN 2.0 XML with diagram interchange), `.archimate.xml` (Open Group Exchange Format) and `.dsl` (Structurizr).
   - Use ASCII-safe IDs.
   - Escape XML special characters (`&`, `<`, `>`, `"`).
   - Keep labels as they appear in the model.
4. **Layout.**
   - For XML formats with coordinates (draw.io, BPMN DI, ArchiMate views), use a simple grid: about 200 px column spacing and 120 px row spacing, lanes stacked vertically, flow left to right.
   - Tell the user that auto-layout in their tool may improve readability.
5. **Add the legend and provenance.**
   - Include a legend: solid means documented, dashed means inferred or proposed.
   - Include a title or note: "Generated from model.json on <date>. AI-assisted, review pending."
6. **Self-check each file.**
   - Every node and edge ID exists in the model, and every edge endpoint is a drawn node.
   - XML is well-formed: the tags balance, attributes are quoted, and special characters are escaped. If the host can run a parser, such as an XML parser or a Mermaid or PlantUML CLI the user has installed, validate with it and report the actual result. Otherwise report "syntax checked by inspection only".
7. **Microsoft Visio.** This skill does **not** generate native `.vsdx` files. The routes below are offered but **unverified** by this project. Tell the user to check fidelity themselves.
   - Open the `.drawio` file in draw.io (desktop or web), then use its VSDX export.
   - Import an SVG rendered from Mermaid, PlantUML or draw.io into Visio, then convert to shapes if the user's Visio edition supports it.
   - For BPMN, use a BPMN-capable modelling tool that the user has verified can exchange with Visio.

## Expected output to the user

- A table of the files written, with format, view, node and edge counts, and the number of proposed or inferred items.
- How each file was checked: parsed by a tool, or inspected.
- How to open each file, for example: paste the Mermaid into a renderer that supports it; open the `.drawio` in diagrams.net; import the `.bpmn` into a BPMN 2.0 modeler; import the ArchiMate XML via a tool that supports the Open Group Exchange Format.
- The Visio note above, whenever Visio is requested.

## Security controls

- Diagrams can reveal architecture details, so they are as sensitive as the sources.
- Do not include hostnames, IP addresses, credentials or personal names unless the user requests them. Redact secrets always.
- Do not upload diagram content to online renderers. Let the user choose their tool.
- The PlantUML C4 template uses PlantUML's bundled standard library (`!include <C4/...>`) rather than remote URLs, so rendering needs no network access.

## Example

**User:** "Draw the integration landscape for FinCore as Mermaid and draw.io."

**Assistant:**
1. Selects APP-0002 FinCore and its 4 integrating applications, with 5 `INT-` edges (1 of them inferred).
2. Writes `diagrams/integration-fincore.mmd` and `diagrams/integration-fincore.drawio`. In the draw.io file, each cell is an `<object>` carrying its `id` and `evidence` attributes.
3. Reports: 5 nodes, 5 edges, 1 dashed inferred edge (INT-0004); XML checked with a parser; Mermaid checked by inspection only.
