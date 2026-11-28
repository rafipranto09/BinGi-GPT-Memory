# Personal Knowledge Base & AI Conversation Archive

> A portable, searchable record of the user's projects, research, decisions, working preferences, and ongoing work.

## Purpose

This repository is the long-term continuity layer for future AI assistants. It is designed to preserve not only facts, but also context, decision history, evidence, uncertainty, and next steps.

## Start Here

1. [Master Index](INDEX.md) — navigation across all subjects.
2. [User Profile & Working Preferences](profile/USER_PROFILE.md) — stable context and collaboration preferences.
3. [Decision Log](governance/DECISION_LOG.md) — current decisions and superseded choices.
4. [Task Tracker](governance/TASK_TRACKER.md) — ongoing work and unresolved items.
5. [Archive Methodology](governance/ARCHIVE_METHODOLOGY.md) — provenance, confidence, and update rules.

## Repository Structure

```text
.
├── README.md
├── INDEX.md
├── profile/
│   └── USER_PROFILE.md
├── governance/
│   ├── ARCHIVE_METHODOLOGY.md
│   ├── DECISION_LOG.md
│   └── TASK_TRACKER.md
├── projects/
│   └── bingi-sales/
│       └── README.md
├── academics/
│   ├── README.md
│   ├── scholarships/
│   ├── research/
│   └── language-learning/
├── business/
│   └── README.md
├── software/
│   └── README.md
├── conversations/
│   └── README.md
└── resources/
    └── README.md
```

Directories will be populated incrementally as source conversations and files are recovered.

## Evidence and Accuracy Rules

Every substantive entry must distinguish:
- **User-confirmed:** explicitly stated by the user.
- **Source-verified:** checked against an identified primary or reliable source.
- **Assistant suggestion:** proposed, not necessarily accepted.
- **Assumption:** provisional and requiring validation.
- **Unverified / missing:** evidence is unavailable or incomplete.
- **Superseded:** historically relevant but no longer current.

Do not turn a proposal into a completed achievement, an assistant-generated value into a measured result, or an old plan into a current requirement.

## Coverage Status

This is an initial archive, not yet a complete export of the user's ChatGPT history. The initial material is based on context available to the assistant at repository initialization. Original chat exports, images, PDFs, and other attachments must be imported and checked to reach comprehensive coverage.

See [Archive Methodology](governance/ARCHIVE_METHODOLOGY.md) for the ingestion workflow.

## Maintenance

- Add new work under the relevant project or subject directory.
- Keep chronological conversation records separate from evergreen project documentation.
- Update the decision log when requirements change.
- Update the task tracker when work starts, completes, or becomes blocked.
- Preserve original filenames and source links in `resources/` where possible.
- Never store passwords, API keys, tokens, or other credentials in this repository.
