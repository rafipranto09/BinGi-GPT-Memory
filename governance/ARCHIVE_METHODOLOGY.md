# Archive Methodology

## 1. Core Principle

Preserve both **what was discussed** and **why it mattered**. A durable project record should include background, objectives, discussion history, evidence, decisions, current state, unresolved questions, and next steps.

## 2. Source Hierarchy

When sources conflict, use this order unless the context requires otherwise:

1. Explicit, recent user instruction.
2. Original user-provided files, screenshots, or source documents.
3. Current primary-source documentation or official websites.
4. Earlier user statements and conversation records.
5. Assistant-generated summaries or suggestions.

A newer user instruction may supersede an older preference. Keep both in the history and clearly label the current one.

## 3. Confidence Labels

Use these labels consistently:

- **CONFIRMED — USER:** directly stated by the user.
- **CONFIRMED — SOURCE:** supported by a cited primary or reliable source.
- **REPORTED:** stated in conversation but not independently verified.
- **PROPOSED:** assistant suggestion or draft.
- **ASSUMPTION:** provisional inference.
- **UNVERIFIED:** needs checking.
- **MISSING:** referenced source or attachment is unavailable.
- **SUPERSEDED:** no longer current, retained for history.

## 4. Recommended Project Document Template

Each major project should contain:

1. Overview and background.
2. Objectives and expected outcomes.
3. Scope and constraints.
4. Research and findings.
5. Important discussions and chronology.
6. Decisions and rationale.
7. References and source materials.
8. Current status and completed work.
9. Open questions, blockers, and risks.
10. Next actions.

## 5. Conversation Ingestion

For each conversation or coherent conversation cluster:

- Preserve the original date and title where available.
- Record user intent and relevant context.
- Retain key questions, corrections, and evolving requirements.
- Summarize assistant responses without presenting them as user-confirmed facts.
- Capture exact decisions and rejected alternatives.
- Link relevant files, screenshots, URLs, and project documents.
- Record unresolved questions and follow-up actions.
- Cross-link the conversation to its project page.

Do not compress away important reasoning or decision changes. Where practical, retain the original exported conversation JSON/HTML in a separate archive or private storage.

## 6. Resource Handling

- Preserve original URLs exactly.
- Keep original filenames when adding attachments.
- Record source, date, description, and related project.
- If a file cannot be recovered, add a missing-resource record rather than inventing a replacement.
- Avoid committing secrets, credentials, personal identity documents, or sensitive medical information.

## 7. Updating the Repository

When a new user decision changes an existing requirement:

1. Update the current-state section.
2. Add an entry to the decision log.
3. Retain the prior requirement in the decision history with a superseded label.
4. Update affected task records and cross-references.

## 8. Completeness

A repository created from partial memory is not a complete account archive. Comprehensive migration requires original ChatGPT data export and systematic ingestion of conversations and attachments. Mark coverage honestly.
