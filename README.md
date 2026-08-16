# Wiki Template

A reusable, project-agnostic Obsidian vault for running a project as a linked knowledge base: raw sources in, synthesized wiki pages out.

Empty by design — every folder ships with an `_index.md` and every note type with a template. Clone it, rename the project, start ingesting.

## Getting started

1. Copy this repo to a new folder (or use it as a GitHub template) and name it after your project.
2. Open the folder as a vault in [Obsidian](https://obsidian.md). Dataview and Templater come pre-configured; enable community plugins when prompted.
3. Edit [CLAUDE.md](CLAUDE.md) — replace `{{PROJECT_NAME}}` and `{{YYYY-MM-DD}}`, and delete the setup line.
4. Fill in [wiki/overview.md](wiki/overview.md) and set your name in [wiki/tasks/\_index.md](wiki/tasks/_index.md) (the "My open tasks" query) and [wiki/tasks/My Tasks.md](wiki/tasks/My%20Tasks.md).
5. Drop your first source into `.raw/`, then write its summary page in [wiki/sources/](wiki/sources/) from [\_templates/source.md](_templates/source.md).

## Layout

| Path | Holds |
|---|---|
| `.raw/` | Immutable source documents — PDFs, docx, transcripts, exports. **Never edited.** Call transcripts go under `.raw/calls/{daily,workshops,other}/`. |
| `wiki/index.md` | Master catalog. Updated on every ingest. |
| `wiki/log.md` | Append-only chronological record, newest at top. |
| `wiki/overview.md` | Executive summary — the page you read first. |
| `wiki/<domain>/` | One folder per note type, each with an `_index.md` listing its pages. |
| `_templates/` | Frontmatter + section scaffolds for each note type. |
| `CLAUDE.md` | The working agreement: structure, conventions, status vocabulary, workflows. |

Domain folders: `sources` · `stakeholders` · `requirements` · `decisions` · `deliverables` · `tech-stack` · `research` · `comms` · `concepts` · `entities` · `questions` · `comparisons` · `architecture` · `canvases` · `notes` · `tasks` · `meta`

## Conventions

- Every note carries YAML frontmatter with at least `type`, `status`, `created`, `updated`, `tags`.
- Links are wikilinks — `[[Note Name]]`. Filenames are unique, so no paths.
- Dates are `YYYY-MM-DD`, always absolute — resolve "next Thursday" before writing it.
- Status vocabularies per note type are listed in [CLAUDE.md](CLAUDE.md).

## Tasks

Write `- [ ]` anywhere in any note; [wiki/tasks/\_index.md](wiki/tasks/_index.md) aggregates them via Dataview. Meeting action items count automatically. Tag the area (`#data` `#db` `#infra` `#qa` `#git`), add `📅 YYYY-MM-DD` for a due date and `⏫`/`🔼`/`🔽` for priority.

## Meeting workflow

Raw transcript → `.raw/calls/{daily|workshops|other}/YYYY-MM-DD-*` → synthesized note in `wiki/comms/YYYY-MM-DD - short-title.md` from [\_templates/meeting.md](_templates/meeting.md), with TL;DR, decisions made, open questions, action items and notable quotes — each linking out to the relevant `decisions/`, `questions/` and `stakeholders/` pages.
