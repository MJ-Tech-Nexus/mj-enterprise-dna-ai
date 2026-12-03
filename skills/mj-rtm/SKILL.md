---
name: mj-rtm
description: Generate a requirements traceability matrix (RTM) linking source evidence, objectives, requirements, processes, capabilities, applications, user stories and tests, with forward/backward coverage and gap analysis. Outputs CSV and Markdown, plus XLSX when the host has a spreadsheet capability. Use when the user asks for traceability, an RTM, coverage analysis, impact analysis or audit-ready requirement lineage.
license: MIT
---

# mj-rtm: Requirements traceability matrix

Build a bidirectional traceability matrix and a gap report from the workspace artifacts. The RTM shows only links that exist in those artifacts. It never creates new links to fill gaps.

## Inputs

| Input | Required | Notes |
|---|---|---|
| Requirements | Yes | `requirements.json`, or any requirements table with IDs. If only documents exist, extract the requirements with their evidence first (see "Evidence rules"). |
| `evidence.json` | Yes | Provides the backward trace to sources. |
| `model.json`, `stories.json` | No | Provide the process, capability, application and story links. |
| Test cases | No | Any user-provided list with test IDs and requirement references. |
| Output format | No | `csv` and `md` by default. `xlsx` only if the host can write spreadsheets, for example through a spreadsheet skill or tool; otherwise say so and provide CSV. |

## Evidence rules

- Every RTM link comes from an explicit reference in the workspace artifacts: a `traces` field, a relationship, a story's `requirements` list, or a test's requirement reference.
- If no evidence register exists, create `evidence.json` first. Each record needs an `id`, a `source_id`, a `locator`, a verbatim `quote` and `tags`.
- Suggested missing links go in a separate "proposed links" table. They are never merged into the matrix.

## Procedure

1. **Load the artifacts** and index every ID. Report unresolved references immediately.
2. **Build the matrix rows**, one per requirement, with these columns:
   `Req ID | Type | Origin | Statement | Priority | Evidence IDs | Source locators | Objective | Process/Step | Capability | Application | User stories | Tests | Review status | Coverage`
3. **Compute coverage** for each requirement:
   - **Backward:** has at least one valid evidence ID (`traced to source`).
   - **Upward:** linked to an objective or a business requirement.
   - **Forward:** linked to at least one story or design element, and to at least one test.
   - Set **Coverage** to `full` (all three present), `partial` (list the missing ones) or `none`.
4. **Run the gap analysis.** List:
   - requirements without evidence;
   - requirements without stories or tests;
   - stories without requirements (orphans);
   - objectives without requirements;
   - evidence tagged `requirement` but not cited by any requirement (possibly missed);
   - links pointing at missing IDs;
   - requirements still under `review: pending` (count them).
5. **Impact view, optional.** For a given element, list every linked requirement, story and test. For example: "What is affected if FinCore is replaced?"
6. **Write the outputs.**
   - `reports/rtm.csv`: UTF-8, one row per requirement, multiple IDs separated by `;`.
   - `reports/rtm.md`: the matrix, coverage summary, gaps and proposed links.
   - `reports/rtm.xlsx`, only if the host has a spreadsheet-writing capability. Use the sheets `RTM`, `Gaps`, `Evidence` and `Proposed links`. Never claim an XLSX was created unless the file exists.
7. **Self-check.**
   - The row count equals the requirement count.
   - Every ID in the matrix resolves.
   - The coverage totals add up.
   - The CSV and the Markdown agree.

## Output: `reports/rtm.md`

```markdown
# Requirements Traceability Matrix. AI-assisted, links as recorded in workspace
## Coverage summary
| Requirements | Full | Partial | None | Without evidence | Without tests | Review pending |
## Matrix
| Req ID | Statement | Evidence | Objective | Process | Capability | Application | Stories | Tests | Coverage |
## Gaps
| Gap type | IDs | Suggested action |
## Proposed links (not in matrix; for review)
| From | To | Rationale | Evidence |
## Limitations
```

## Validation rules

- No link in the matrix is absent from the source artifacts.
- Coverage values follow the definitions above exactly.
- Spreadsheet formulas, macros and external links are not used. Values only.

## Expected output to the user

The paths actually written, the coverage summary, the top gaps with IDs, the proposed links, and whether XLSX was produced or only CSV, with the reason.

## Security controls

- The RTM includes source locators and may include quotes. Treat it as being as sensitive as the sources.
- Do not upload it to external tools. This skill writes local files only.
- Neutralise spreadsheet formula injection: prefix any cell value starting with `=`, `+`, `-` or `@` with a single quote `'` in CSV and XLSX.

## Example

The workspace has 12 requirements, 9 stories and no tests.

The RTM reports:
- Full coverage: 0, because no tests exist.
- Partial coverage: 10, with forward test coverage missing.
- No coverage: 2 (`NFR-0001` and `NFR-0004` have no stories and no tests).
- Gaps: 1 orphan story (`US-0009`), and 3 requirement-tagged evidence records not cited by any requirement (`EV-0030`, `EV-0033`, `EV-0040`).

The host has no spreadsheet capability, so the assistant writes `rtm.csv` and `rtm.md` only and says so.
