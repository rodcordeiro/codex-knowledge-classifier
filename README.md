# codex-knowledge-classifier

Codex skill for turning articles, posts, documentation, papers, videos, and other knowledge sources into structured Markdown notes with a reliability score.

The goal is intentionally small: keep Markdown as the source of truth, make source quality explicit, and avoid building a database or MCP server before the workflow proves it needs one.

## What It Does

`classify-knowledge-source` helps Codex:

- read and classify external sources;
- extract basic metadata;
- summarize useful ideas and practical applicability;
- assign a reliability score from 1 to 5;
- explain the reason for the score;
- generate Markdown notes for Obsidian or another Markdown knowledge base;
- flag limitations, risks, and weak evidence.

## Repository Structure

```text
skills/
  classify-knowledge-source/
    SKILL.md
    agents/
      openai.yaml
    references/
      obsidian-note-template.md
      rubric.md
```

- `SKILL.md`: main workflow used by Codex.
- `references/rubric.md`: reliability scoring rubric.
- `references/obsidian-note-template.md`: suggested Markdown note format for Obsidian-style vaults.
- `agents/openai.yaml`: UI metadata for Codex skill surfaces.

## Installation

Clone this repository and expose the skill folder to Codex.

On Windows PowerShell:

```powershell
New-Item -ItemType Junction `
  -Path "$env:USERPROFILE\.codex\skills\classify-knowledge-source" `
  -Target "<repo-path>\skills\classify-knowledge-source"
```

On macOS/Linux:

```bash
ln -s "<repo-path>/skills/classify-knowledge-source" \
  "$HOME/.codex/skills/classify-knowledge-source"
```

Replace `<repo-path>` with the path where this repository was cloned.

## Usage

In Codex, ask explicitly:

```text
Use $classify-knowledge-source to classify this article: https://example.com/post
```

Or ask Codex to persist the result:

```text
Use $classify-knowledge-source to register this source in my Obsidian vault: https://example.com/post
```

The skill expects Codex to check for duplicates before creating a new note when it has access to the target knowledge base.

## Reliability Scores

Scores use a 1 to 5 rubric:

- `5`: primary or highly authoritative source.
- `4`: strong practical evidence.
- `3`: useful but ordinary secondary source.
- `2`: weak or poorly verified claim.
- `1`: dubious, unsafe, or untrustworthy source.

The score should always include a short reason. Popularity alone should not increase reliability.

## Recommended Workflow

1. Start with the skill and Markdown notes.
2. Store classified notes in a dedicated folder in your vault or knowledge base.
3. Query notes with Obsidian, Dataview, ripgrep, or your editor.
4. Add a CLI only when validation, deduplication, indexing, or reporting becomes repetitive.
5. Add MCP only if multiple clients need tool-level access to the same classified source base.

## Example Note Fields

Persisted notes should include at least:

- source URL or explicit origin;
- capture date;
- source type;
- categories or tags;
- reliability score;
- reliability reason;
- summary;
- applicability;
- risks or limitations.

See `skills/classify-knowledge-source/references/obsidian-note-template.md` for the full template.

## Validation

If you have the Codex skill creator utilities available, validate the skill with:

```bash
python path/to/quick_validate.py skills/classify-knowledge-source
```

At minimum, make sure `SKILL.md` starts directly with YAML frontmatter:

```yaml
---
name: classify-knowledge-source
description: ...
---
```

Use UTF-8 without BOM. Some skill parsers require the first byte of `SKILL.md` to be the first `-` in `---`.

## License

No license has been selected yet. Add a license before accepting external contributions.
