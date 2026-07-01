# Repository Guidelines

## Purpose

This repository hosts Codex skills and supporting references for classifying knowledge sources into durable Markdown notes.

## Structure

- `skills/`: Codex skills.
- `skills/<skill-name>/SKILL.md`: required skill instructions.
- `skills/<skill-name>/references/`: supporting reference files loaded only when needed.
- `skills/<skill-name>/agents/openai.yaml`: UI metadata for the skill.

## Editing Rules

- Keep `SKILL.md` concise and procedural.
- Move detailed rubrics, templates, and examples into `references/`.
- Do not add scripts until the workflow proves repetitive enough to justify deterministic automation.
- Validate skills with the system `quick_validate.py` script after changes.

## Naming

- Skill folders use lowercase hyphen-case.
- Skill names must match their folder names.

## Validation

Run:

```powershell
python C:\Users\rodrigo.cordeiro\.codex\skills\.system\skill-creator\scripts\quick_validate.py .\skills\classify-knowledge-source
```
