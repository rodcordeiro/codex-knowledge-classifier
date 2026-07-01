---
name: classify-knowledge-source
description: Classify posts, articles, links, documentation, papers, social posts, videos, and other knowledge sources into structured Markdown notes with reliability scoring. Use when Codex is asked to register, classify, summarize, score, compare, or ingest a source into an Obsidian vault, Markdown knowledge base, or durable memory workflow.
---

# Classify Knowledge Source

## Goal

Transform an external source into a durable, searchable knowledge note. Preserve useful context, separate evidence from opinion, and assign a reliability score before the source enters the knowledge base.

## Workflow

1. Read the source content. If only a URL is provided, fetch the page when allowed and keep the canonical URL.
2. Check the target knowledge base for duplicates by URL and title before creating a new note.
3. Extract metadata: title, author, publisher/platform, publication date, capture date, source type, URL, and language.
4. Summarize the source in practical terms: thesis, useful ideas, applicability, risks, and limitations.
5. Score reliability from 1 to 5 using `references/rubric.md`.
6. Create or update a Markdown note using `references/obsidian-note-template.md` when the user wants persistence.
7. Link the note to relevant index notes or categories when the target repository has an established convention.
8. State unresolved assumptions and avoid inventing business rules or source facts.

## Default Storage

Prefer Markdown as the source of truth. Use SQLite, JSON indexes, or MCP only after the Markdown flow has enough volume to justify automation.

For Obsidian vaults, keep the filename convention of the target vault. If no convention exists, use a stable slug plus capture date: `YYYYMMDD-source-slug.md`.

## Reliability Rules

Use `references/rubric.md` for scoring. The score must include a short reason, not just a number.

Do not let popularity alone determine reliability. Engagement can support prioritization, but authority, reproducibility, verifiability, and incentives matter more.

## Output Modes

When the user asks for discussion or evaluation, return the classification in the chat without writing files.

When the user asks to register, ingest, save, or add to the base, create the Markdown note and report the path, score, and any unresolved assumptions.

When the source is weak or promotional, still register it if the user asks, but mark the caveat clearly and use a lower reliability score.

## Required Fields

Every persisted note must include:

- source URL or explicit origin
- capture date
- reliability score
- reliability reason
- source type
- categories or tags
- summary
- applicability
- risks or limitations

## Escalation Path

Start with this skill and Markdown notes. Add a CLI only when validation, deduplication, reporting, or indexing becomes repetitive. Add MCP only when multiple clients need tool-level access to the same knowledge base.
