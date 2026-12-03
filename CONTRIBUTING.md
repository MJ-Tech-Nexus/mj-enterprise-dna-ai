# Contributing

Contributions to the public skills and documentation are welcome under the MIT License.

## Ground rules

- **Skills are instructions, not code.** Do not add source code, binaries, install steps or dependencies on any external engine or CLI.
- **Evidence first.** Every skill must require verbatim evidence (`EV-` IDs), forbid fabrication, and separate documented, inferred and proposed content.
- **Independence.** Each `SKILL.md` must work on its own, with Inputs, Procedure, Output, Validation rules, Expected output, Security controls and Example.
- **Honest compatibility.** Only document host or format support you have tested. Update `docs/compatibility.md` with what you verified, how, and on which versions.
- **No real data.** Use synthetic fixtures only (see `examples/sample-inputs/`). Never submit customer, employer or personal data.
- No TODOs or placeholders in merged content.

## Validate before submitting

```sh
# Claude Code (2.1.x or later)
claude plugin validate .
claude plugin validate . --strict          # shows remaining advisory warnings

# Local trial without installing
claude --plugin-dir .

# Codex CLI (install into an isolated CODEX_HOME if you do not want to change your config)
codex plugin marketplace add ./
codex plugin add mj-enterprise-dna-ai@mj-enterprise-dna-ai
```

Check each SKILL.md:
- the frontmatter `name` matches the folder;
- the `description` is 1024 characters or fewer;
- every diagram template in `skills/mj-diagram/references/formats.md` stays well-formed (parse the XML templates with any XML parser).

## Pull requests

Describe:
- what changed;
- which hosts and versions you tested on;
- the validation output;
- any capability that remains unverified.
