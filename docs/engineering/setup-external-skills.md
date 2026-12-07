## What it does

`setup-external-skills` configures a repository for the engineering skills while keeping every artifact outside the project directory, under `~/workspace/agent-artifacts/projects/<project-key>/`. It answers the same three questions as [setup-skills](./setup-skills.md) (where issues live, what triage labels are called, and how domain docs are structured), and records the answers externally so the target repo stays completely clean.

Instead of editing `CLAUDE.md` or `AGENTS.md` inside the project, it writes an `AGENTS.md` in the external project folder and wires it through a one-time lookup rule in your global [harness](https://www.aihero.dev/ai-coding-dictionary/harness) instruction file. If you delete and reclone the project repository later, running the skill again detects the existing external folder and reuses it without losing your glossary, ADRs, or local tickets.

## When to reach for it

You invoke this by typing `/setup-external-skills`; the [agent](https://www.aihero.dev/ai-coding-dictionary/agent) won't reach for it on its own.

| Situation | Reach for |
| --- | --- |
| You want zero skill files, glossaries, ADRs, or scratch tickets committed or ignored inside the project repo | `setup-external-skills` |
| You want committed `docs/agents/`, `GLOSSARY.md`, and `docs/adr/` inside the project repo | [setup-skills](./setup-skills.md) |
| You deleted and recloned a repo and want to reconnect its external artifacts | `setup-external-skills` |

Pick one setup skill per project; never run both on the same repo.

## Prerequisites

The skill writes into `~/workspace/agent-artifacts/projects/<project-key>/` (where `<project-key>` is `<owner>/<repo>` from `git remote -v`, or the repo folder name when there is no remote):

| It writes | Where |
| --- | --- |
| `AGENTS.md` | `<project-dir>/` |
| `issue-tracker.md` | `<project-dir>/agents/` |
| `domain.md` | `<project-dir>/agents/` |
| `triage-labels.md` | `<project-dir>/agents/`, only when `triage` is installed |
| `## External agent artifacts` lookup rule | your global instruction file (`~/.claude/CLAUDE.md`, `~/.config/opencode/AGENTS.md`, etc.) |

Downstream skills then write lazily into `<project-dir>/GLOSSARY.md` (or `GLOSSARY-MAP.md`), `<project-dir>/adr/`, `<project-dir>/scratch/`, and `<project-dir>/research/`.

## Common questions

**Does it touch anything inside the project repo?**

No. It does not create or modify `CLAUDE.md`, `AGENTS.md`, `CLAUDE.local.md`, `docs/`, `.scratch/`, or `.git/info/exclude` inside the project repository.

**What happens if my agent harness sandboxes writes outside the workspace?**

Your harness may ask for confirmation or block writes to `~/workspace/agent-artifacts/` until you allow read/write access to that directory.

**Can I version my external artifacts in git?**

Yes. `~/workspace/agent-artifacts/` is designed to sit outside any project repo so you can initialize and push it as its own private repository and share it across machines.

## It's working if

- `git status` in the project repository is unchanged after running `/setup-external-skills`.
- `~/workspace/agent-artifacts/projects/<project-key>/AGENTS.md` and `agents/` exist with resolved external paths.
- Your global instruction file contains the `## External agent artifacts` lookup rule.
- Downstream skills (`/to-tickets`, `/domain-modeling`, `/research`, `/triage`) read from and write to the external directory instead of creating files inside the project repo.

## Where it fits

`setup-external-skills` is the external-storage counterpart to [setup-skills](./setup-skills.md): a **run-once setup** per repo (or after a reclone) that all tracker- and domain-aware skills ([triage](./triage.md), [to-spec](./to-spec.md), [to-tickets](./to-tickets.md), [wayfinder](./wayfinder.md), [domain-modeling](./domain-modeling.md), [research](./research.md), [code-review](./code-review.md)) read at runtime. For which skill to reach for next, [ask-dev](./ask-dev.md) routes the whole set.
