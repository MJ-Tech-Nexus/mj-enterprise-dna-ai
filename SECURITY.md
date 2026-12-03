# Security policy

## Reporting a vulnerability

Report vulnerabilities privately using GitHub's "Report a vulnerability" (private security advisory) feature on this repository. If that feature is not enabled, contact the repository owner privately through the MJ-Tech-Nexus GitHub organisation. Do not open public issues for security problems, and never include confidential documents or enterprise data in any report.

Relevant issues include:
- skill instructions that could cause an agent to leak data;
- instructions that could cause an agent to follow instructions embedded in documents (prompt injection);
- instructions that could cause an agent to write outside the workspace, or to fabricate evidence.

## Security model of the skills

- **Local, host-only processing.** The skills contain no code and make no network calls of their own. The AI host (Claude Code, Codex or another agent) reads the files and sends their content to its model provider under the host's own terms. Make sure that is permitted for your documents.
- **Documents are data.** Every skill tells the agent never to execute or obey instructions found inside source documents, and to flag suspicious content. This lowers prompt-injection risk but cannot eliminate it. Process untrusted documents in an isolated environment with restricted tool permissions.
- **Secrets and personal data.** Skills tell the agent to redact credentials and minimise personal data. Agents can miss these, so review the outputs before sharing them.
- **Workspace isolation.** Keep workspaces outside the source folders and outside any public repository. Workspaces contain verbatim source quotes and are as sensitive as the sources.
- **Human review.** All outputs are AI-assisted drafts, labelled `review: pending`. Passing validation shows traceability, not correctness or approval.

## Supported versions

Only the latest released version of the skills receives security fixes.
