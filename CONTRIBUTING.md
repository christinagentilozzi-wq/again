# Contributing

Thanks for contributing to Christina's Design Studio. This guide explains how to use the repository templates and how to log AI-assisted work.

## Where to find templates
- Templates are in `skills-templates/`.
- Use the appropriate template (case study, persona, research plan, journey map, usability test, wireframe, prototype presentation) as the starting point for any new project.

## Creating a new case study
1. Copy the `case-study-template.md` from `skills-templates/` into `case-studies/<project-name>/` and rename it to `README.md` or `<project-name>-case-study.md`.
2. Add organized folders: `research/`, `personas/`, `journey-maps/`, `wireframes/`, `prototypes/`, `final-presentation/`.
3. Place source files (Figma links, images, transcripts) inside those folders and add a brief `README.md` where useful.

## Using the other templates
- `persona-template.md`: create one file per persona in the `personas/` folder.
- `research-plan-template.md`: keep research plans and raw notes in `research/`.
- `journey-map-template.md`: export visual journey maps (PNG/SVG) and include a short markdown summary.
- `usability-test-plan-template.md`: store recordings/transcripts under `research/` and summarize findings in the case-study README.
- `wireframe-template.md` and `prototype-presentation-template.md`: include image exports or prototype links.

## Naming & Versioning
- Use lowercase, hyphen-separated folder names (e.g., `kitchen-chaos`).
- Add dates to draft filenames where helpful: `research-notes-2025-12-11.md`.

## AI Collaboration Logging (required)
All meaningful AI-assisted actions must be recorded in `ai-collaboration-log.md`.

Entry template (copy into `ai-collaboration-log.md` or use this as a reminder):
- Date: YYYY-MM-DD
- Tool: (e.g., Claude, Gemini, Canva AI, Assistant)
- Purpose: short description of what AI was asked to do
- Prompt (redact sensitive data if needed):
- AI output summary: one-line description
- Human edits / decisions: what you changed or accepted
- Attribution / notes: privacy, data used, consent

Example entry:
- Date: 2025-12-11
- Tool: Assistant (AI)
- Purpose: Rewrite `README.md` and scaffold case-study folders
- Prompt: (redacted)
- AI output summary: Portfolio-style README and scaffold created
- Human edits / decisions: Verified content, adjusted brand colors
- Attribution / notes: Reviewed by Christina; no personal data included

## Commits and PRs
- Make small, focused commits; reference the case-study or template used in the commit message.
- Open a PR for changes that affect shared templates or the repository structure.
- Tag PRs with labels like `template`, `case-study`, `ai-log` when applicable.

## Code of Conduct
- Be respectful and professional.
- Ensure any personal data or third-party material has the right permissions before including it in the repo.

## Questions
If you're unsure about how to organize content or log AI work, open an issue and tag `contributor-help`.

Thank you for keeping our portfolio organized and transparent.