# {{PROJECT_NAME}}: LLM Wiki

Mode: C (Business/Project) + research + comms extensions
Purpose: Organize the {{PROJECT_NAME}} project — requirements, research, transcripts, tech-stack decisions — into a linked knowledge base.
Created: {{YYYY-MM-DD}}

> **Setup:** replace `{{PROJECT_NAME}}` and `{{YYYY-MM-DD}}` above, then delete this line.

## Structure

```
vault/
├── .raw/                   # immutable source documents (PDFs, docx, transcripts, exports)
│   └── calls/              # raw call transcripts — daily / workshops / other
├── wiki/
│   ├── index.md            # master catalog
│   ├── log.md              # chronological record (newest at top)
│   ├── overview.md         # executive summary of the project
│   ├── sources/            # one summary page per ingested raw source
│   ├── stakeholders/       # team members, decision-makers, key contacts
│   ├── requirements/       # business, functional, non-functional requirements
│   ├── decisions/          # scoping + technical decisions with rationale (ADR-style)
│   ├── deliverables/       # milestones, artifacts, outputs
│   ├── tech-stack/         # evaluated tools, services, frameworks
│   ├── research/           # external research, benchmarks, prior art
│   ├── comms/              # synthesized meeting notes + key threads
│   ├── concepts/           # domain concepts
│   ├── entities/           # products, companies, competitors, integrations
│   ├── questions/          # open questions awaiting answers
│   ├── comparisons/        # vendor/tech/approach comparisons
│   ├── architecture/       # diagrams, component models
│   ├── canvases/           # Obsidian canvases for visual work
│   ├── notes/              # loose / scratch notes
│   ├── tasks/              # tasks board (_index) + personal lists
│   └── meta/               # dashboards, lint reports, conventions
├── _templates/             # note templates
└── CLAUDE.md               # this file
```

## Conventions

- **Naming: the project is always "{{PROJECT_NAME}}".** The name of a personal local folder or GitHub account that some repos sit under must NEVER appear in any note, link, path, commit message, or deliverable — it is a personal space, not a company or project. Don't copy local filesystem paths containing it; use repo-relative paths or plain repo names instead.
- All notes use YAML frontmatter: `type`, `status`, `created`, `updated`, `tags` (minimum).
- Wikilinks use `[[Note Name]]` format — filenames are unique, no paths needed.
- `.raw/` contains source documents — **never modify them**.
- `wiki/index.md` is the master catalog — update on every ingest.
- `wiki/log.md` is append-only — never edit past entries. New entries go at the **top**.
- Date format: `YYYY-MM-DD`. Convert relative dates ("next Thursday") to absolute dates.

## Status vocabulary

- **Requirements**: `draft | under-review | confirmed | descoped | deferred`
- **Decisions**: `proposed | accepted | superseded | rejected`
- **Deliverables**: `not-started | in-progress | blocked | delivered`
- **Questions**: `open | answered | parked`
- **Entities/Concepts**: `seed | developing | mature`

## Meeting notes workflow

1. Drop the raw transcript/export into `.raw/calls/{daily|workshops|other}/` with a `YYYY-MM-DD` prefix.
2. Create the synthesized note in `wiki/comms/` (`YYYY-MM-DD - short-title.md`), using `_templates/meeting.md`.
3. Required sections: TL;DR · Decisions made · Open questions raised · Action items · Notable quotes.
4. Link out to `decisions/`, `questions/`, and `stakeholders/` pages.

## Operations

- **Ingest**: drop a source in `.raw/`, then synthesize a page under the right `wiki/` folder.
- **Query**: ask a question — read `index.md` → domain indexes → pages.
- **Save**: say "save this" to file the current conversation/answer.
- **Tasks**: write `- [ ]` checkboxes in any note; `wiki/tasks/_index.md` (Dataview) aggregates all open tasks. Personal list: `wiki/tasks/My Tasks.md`.

## Task conventions

- Checkbox `- [ ]` anywhere; done = `- [x]`. Meeting **action items** count as tasks automatically.
- Area tag: `#data` `#db` `#infra` `#qa` `#git`. Due: `📅 YYYY-MM-DD`. Priority: `⏫` / `🔼` / `🔽`.
- Link the tracker task inline, e.g. `([ABC-31](url))`.
- Board uses **Dataview** (installed); the **Tasks** plugin is optional (1-click) for due-date/priority queries.
