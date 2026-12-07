# Domain Docs (External)

How the engineering skills should consume and update this repo's domain documentation, stored externally under `<project-dir>` (`~/workspace/agent-artifacts/projects/<project-key>`).

## Configured locations

- **Glossary**: `<project-dir>/GLOSSARY.md` (or `<project-dir>/GLOSSARY-MAP.md` for multi-context repos)
- **ADR directory**: `<project-dir>/adr/` (for multi-context repos, also `<project-dir>/contexts/<context>/adr/`)
- **Research directory**: `<project-dir>/research/`

Do not create or write `GLOSSARY.md`, `GLOSSARY-MAP.md`, or `docs/adr/` inside the project repository.

## Before exploring, read these

- **`<project-dir>/GLOSSARY.md`**, or
- **`<project-dir>/GLOSSARY-MAP.md`** if it exists: it points at one `GLOSSARY.md` per context. Read each one relevant to the topic.
- **`<project-dir>/adr/`**: read ADRs that touch the area you're about to work in. In multi-context repos, also check `<project-dir>/contexts/<context>/adr/` for context-scoped decisions.

If any of these files don't exist, **proceed silently**. Don't flag their absence; don't suggest creating them upfront. The `/domain-modeling` skill (reached via `/interview-with-docs` and `/improve-codebase-architecture`) creates them lazily at the configured external paths when terms or decisions actually get resolved.

## File structure

Single-context repo (most repos):

```
<project-dir>/
├── AGENTS.md
├── agents/
│   ├── issue-tracker.md
│   └── domain.md
├── GLOSSARY.md
├── adr/
│   ├── 0001-event-sourced-orders.md
│   └── 0002-postgres-for-write-model.md
└── research/
```

Multi-context repo (presence of `<project-dir>/GLOSSARY-MAP.md`):

```
<project-dir>/
├── AGENTS.md
├── agents/
├── GLOSSARY-MAP.md
├── adr/                               ← system-wide decisions
└── contexts/
    ├── ordering/
    │   ├── GLOSSARY.md
    │   └── adr/                       ← context-specific decisions
    └── billing/
        ├── GLOSSARY.md
        └── adr/
```

## Use the glossary's vocabulary

When your output names a domain concept (in an issue title, a refactor proposal, a hypothesis, a test name), use the term as defined in `GLOSSARY.md`. Don't drift to synonyms the glossary explicitly avoids.

If the concept you need isn't in the glossary yet, that's a signal: either you're inventing language the project doesn't use (reconsider) or there's a real gap (note it for `/domain-modeling`).

## Flag ADR conflicts

If your output contradicts an existing ADR, surface it explicitly rather than silently overriding:

> _Contradicts ADR-0007 (event-sourced orders), but worth reopening because…_
