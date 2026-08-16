---
type: meta
title: "Tasks Board"
status: active
created: 2026-08-17
updated: 2026-08-17
tags: [meta, index, tasks]
---

# Tasks Board

Write tasks as `- [ ]` checkboxes in **any** note (comms action items, [[My Tasks]], deliverables…). This board aggregates them automatically via Dataview. See [Conventions](#conventions) below.

## 📋 My open tasks

```dataview
TASK WHERE !completed AND contains(text, "REPLACE-WITH-YOUR-NAME")
```

## 🗂 All open tasks (by note)

```dataview
TASK WHERE !completed
```

## ✅ Recently completed

```dataview
TASK WHERE completed
```

## Conventions

- `- [ ]` task text, optional **area tag**: `#data` `#db` `#infra` `#qa` `#git`
- **Due date:** `📅 YYYY-MM-DD`   ·   **Priority:** `⏫` high / `🔼` medium / `🔽` low *(rendered/queryable once the Tasks plugin is installed)*
- **Link the tracker task inline:** `([ABC-31](https://tracker.example.com/...))`
- Mark done with `- [x]`

> [!key-insight] Optional: Tasks plugin
> Pure Dataview (above) already works. For 📅 due-date filtering + priority sorting, install the **Tasks** community plugin: *Settings → Community plugins → Browse → "Tasks" → Install & Enable*. Then you can add e.g. a "Due soon" query:
> <!-- ```dataview
> TASK WHERE !completed AND due AND due <= date(today) + dur(7 days) SORT due
> ``` -->
