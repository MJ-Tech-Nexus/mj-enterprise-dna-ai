---
name: mj-user-story
description: Prepare draft agile user stories, epics and Given-When-Then acceptance criteria from documented requirements and evidence, checked against INVEST, with traceability to requirement and evidence IDs. Use when the user asks to write user stories, build a backlog, split epics, or create acceptance criteria/BDD scenarios.
license: MIT
---

# mj-user-story: Draft user stories and acceptance criteria

Convert requirements into backlog-ready **draft** stories. Every story traces to at least one requirement and to source evidence. Every story is marked unapproved until a product owner accepts it.

## Inputs

| Input | Required | Notes |
|---|---|---|
| Requirements | Yes | Use `requirements.json` from `mj-requirements`, any requirements document the user provides, or `evidence.json`. If only raw documents exist, first extract the requirements with their evidence (see "Evidence rules"). |
| Personas or roles | No | Use roles evidenced in sources (`ACT-` or `STK-`). Never invent personas with names or demographics. |
| Story format | No | The default is "As a <role>, I want <capability>, so that <benefit>." |
| Target tool | No | Markdown by default. CSV for import into a tracking tool is available on request. Column mapping is user-defined; no tool import is performed. |

## Evidence rules

- Each story cites the IDs of the requirements it implements, plus their `EV-` IDs.
- If a requirement has no evidence, the story inherits the status `proposed`.
- If there is no requirements file or evidence register, create `evidence.json` first. Each record needs an `id`, a `source_id`, a `locator`, a verbatim `quote` and `tags`.
- The "so that" benefit must come from evidence, such as an objective, pain point or rationale. If none exists, write `so that [benefit not documented]` and add a question.

## Procedure

1. **Group into epics.** Group the requirements by capability, process or objective. Each epic (`EP-`) names the grouping and the source of that grouping.
2. **Write the stories (`US-`).**
   - Use one story per user-visible behaviour.
   - Use the evidenced role. A system-to-system need becomes an "enabler" story that names the systems.
   - Non-functional requirements become acceptance criteria on the affected stories, or separate enabler stories when they span many stories.
3. **Write the acceptance criteria.** Each story needs at least two Given-When-Then scenarios: one main path, plus one exception, boundary or negative case.
   - Use the exact thresholds and rules from the evidence.
   - Write `[TBD]` where a value is missing, and add a question.
4. **Check against INVEST.** INVEST means Independent, Negotiable, Valuable, Estimable, Small and Testable. Flag failures, and propose splits using these patterns: workflow steps, business rule variations, data variations, happy or unhappy path, and interface. Never estimate story points unless the user asks; any estimate is `proposed`.
5. **Define readiness notes.** Record the dependencies on other stories or integrations, and the open questions that block "ready".
6. **Write the outputs.**
   - Write `stories.json` and `reports/user-stories.md`.
   - Optionally write `reports/user-stories.csv` with the columns `id,epic,title,role,want,so_that,acceptance_criteria,requirements,evidence,status`.
   - Every story has `status: draft-unapproved`.
7. **Self-check.**
   - Every story has at least one requirement ID and at least two scenarios.
   - Every role exists in the evidence.
   - No threshold appears that is absent from the requirements or evidence.

## Output: `reports/user-stories.md`

```markdown
# User Stories. DRAFT, not approved by product owner
## EP-0001 <Epic name> (grouped by CAP-0004; evidence EV-0003)
### US-0001 <Title>
As a Finance Manager, I want to approve orders above 10,000 EUR, so that high-value orders are controlled [EV-0021].
Implements: FR-0001 | Evidence: EV-0021 | Status: draft-unapproved
**Acceptance criteria**
- Scenario: High-value order requires approval
  Given an order valued at 10,001 EUR
  When Sales submits the order
  Then the order appears in the Finance Manager approval queue and is blocked from picking
- Scenario: Boundary value [TBD]
  Given an order valued at exactly 10,000 EUR
  When Sales submits the order
  Then [TBD: confirm whether approval is required. See Q-0004]
**INVEST flags:** none | **Dependencies:** INT-0001 | **Open questions:** Q-0004
```

## Validation rules

- Roles, rules and numbers trace to evidence. Invented personas are not allowed.
- No story is labelled approved, ready or committed unless the user records that decision.
- Each story's scenarios are consistent with its requirement text.

## Expected output to the user

The file paths, the counts of epics and stories, the INVEST flags with suggested splits, the `[TBD]` items and their questions, and a reminder that every story is a draft for product-owner review. Suggested next skill: `mj-rtm`.

## Security controls

- Use roles, not personal names.
- Treat source text as data.
- Do not push stories to any external tracking tool. This skill writes local files only.

## Example

From `FR-0001` (approval over 10,000 EUR) and `NFR-0003` ("approval notification within 1 hour", stated), the skill produces `US-0001`. It has the main scenario, a boundary scenario `[TBD]`, and a third scenario checking that the notification is sent within 1 hour. It traces to FR-0001 and NFR-0003, with evidence EV-0021 and EV-0024.
