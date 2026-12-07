---
name: setup-external-skills
description: "Configure this repo for the engineering skills using external artifact storage under ~/workspace/agent-artifacts, keeping the project repository clean."
disable-model-invocation: true
---

# Setup External Skills

Scaffold the per-repo configuration and artifact paths that the engineering skills assume under `~/workspace/agent-artifacts/projects/<project-key>/`, without creating or modifying any files inside the project repository:

- **Issue tracker**: where issues live (GitHub, GitLab, external local markdown under `scratch/`, or another tracker)
- **Triage labels**: the strings used for the five canonical triage roles
- **Domain docs**: external paths for `GLOSSARY.md` (or `GLOSSARY-MAP.md`), ADRs, and research notes

This is a prompt-driven skill, not a deterministic script. Explore, present what you found, confirm with the user, then write. Never create or edit files inside the project repository.

## Process

### 1. Explore

Look at the current repo and the external artifact directory to understand the starting state. Read whatever exists; don't assume:

- `git remote -v` and `.git/config`: derive `<project-key>` as `<owner>/<repo>` (strip protocol, host, and `.git`), or fall back to the repo root folder name if there is no remote.
- `~/workspace/agent-artifacts/projects/<project-key>/`: check whether this directory already exists and what files are present (`AGENTS.md`, `agents/issue-tracker.md`, `agents/domain.md`, `agents/triage-labels.md`, `GLOSSARY.md`, `GLOSSARY-MAP.md`, `adr/`, `scratch/`, `research/`).
- Global harness instruction files (check which exist on this machine, e.g. `~/.claude/CLAUDE.md`, `~/.config/opencode/AGENTS.md`, `~/.codex/AGENTS.md`): check whether an `## External agent artifacts` lookup block is already present.
- Is the `triage` skill installed? (a `triage` skill folder alongside this one, or `triage` in your available skills.) This decides whether Section B runs at all.
- [Bounded contexts](https://martinfowler.com/bliki/BoundedContext.html), in the DDD sense. Almost every repo has just one.

### 2. Present findings and ask

Summarise what's present and what's missing, including the derived `<project-key>` and external path `~/workspace/agent-artifacts/projects/<project-key>/`.

If `AGENTS.md` and `agents/` already exist in `~/workspace/agent-artifacts/projects/<project-key>/` (for example after deleting and recloning the project repo), ask:

> Existing external artifacts found at `~/workspace/agent-artifacts/projects/<project-key>/`. Reuse this setup as-is, or reconfigure? (recommended: **reuse**)

If the user chooses **reuse**, skip Sections A to C and move straight to checking the global lookup rule in Step 3.

Otherwise, take the sections in order. One section, one answer, then the next. Lead each section with the recommended answer so the user can accept it in a word. Give a one-line explainer only when the choice genuinely branches; skip the section entirely when exploration already settled it (Section B when `triage` isn't installed, Section C when there's only one bounded context).

**Section A: Issue tracker.**

> Explainer: The "issue tracker" is where issues live for this repo. Skills like `to-tickets`, `triage`, and `to-spec` read from and write to it. Pick the place you actually track work for this repo.

Default posture: if a `git remote` points at GitHub, propose that. If a `git remote` points at GitLab (`gitlab.com` or a self-hosted host), propose GitLab. Otherwise (or if the user prefers), offer:

- **GitHub**: issues live in the repo's GitHub Issues (uses the `gh` CLI)
- **GitLab**: issues live in the repo's GitLab Issues (uses the [`glab`](https://gitlab.com/gitlab-org/cli) CLI)
- **Local markdown (external)**: issues live as markdown files under `~/workspace/agent-artifacts/projects/<project-key>/scratch/<feature>/` (keeps the project repo untouched)
- **Other** (Jira, Linear, etc.): ask the user to describe the workflow in one paragraph; the skill will record it as freeform prose

Record the choice in `~/workspace/agent-artifacts/projects/<project-key>/agents/issue-tracker.md`. The GitHub and GitLab templates carry a "PRs as a request surface" flag, defaulted **off**. Leave it off: a user who wants external PRs in the triage queue can flip the flag in the file later.

A GitHub or GitLab tracker needs a reachable repo. When the user picks one and no `git remote` points at that host, get the repo URL from them and wire it up (`git init` if needed, `git remote add origin <url>`) before going further. Done when `gh repo view` / `glab repo view` prints the project from inside this directory; if it can't, stop and tell the user what's missing.

**Section B: Triage label vocabulary.** Skip this section entirely if the `triage` skill isn't installed (exploration told you), since an uninstalled skill needs no labels.

If it is installed, ask exactly one question:

> Do you want to keep the default triage labels? (recommended: **yes**)

The defaults are the five canonical roles, each label string equal to its name: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. On **yes**, write them as-is. Only if the user says no, usually because their tracker already uses other names (e.g. `bug:triage` for `needs-triage`), collect the overrides so `triage` applies existing labels instead of creating duplicates.

**Section C: Domain docs.** Default to **single-context** (one `GLOSSARY.md` + `adr/` inside `~/workspace/agent-artifacts/projects/<project-key>/`). This fits almost every repo; write it without asking.

Offer **multi-context** (a `GLOSSARY-MAP.md` pointing to per-context glossary files inside `~/workspace/agent-artifacts/projects/<project-key>/contexts/<context>/`) only when exploration found several bounded contexts. Then confirm which layout they want.

### 3. Confirm and edit

Show the user a draft of:

- `~/workspace/agent-artifacts/projects/<project-key>/AGENTS.md` (the `## Agent skills` block with resolved external paths)
- The contents of `agents/issue-tracker.md`, `agents/domain.md`, and `agents/triage-labels.md` (the last only when `triage` is installed)
- Any missing `## External agent artifacts` global lookup rule to add to their global harness instruction file(s) (ask which global files to update if more than one exists)

Let them edit before writing. Confirm that no files inside the project repo will be touched.

### 4. Write

Create `~/workspace/agent-artifacts/projects/<project-key>/` (and `agents/` inside it) if needed.

Write `~/workspace/agent-artifacts/projects/<project-key>/AGENTS.md` (updating the `## Agent skills` section in-place if the file already exists):

```markdown
## Agent skills

### Issue tracker

[one-line summary of where issues are tracked]. See `~/workspace/agent-artifacts/projects/<project-key>/agents/issue-tracker.md`.

### Triage labels

[one-line summary of the label vocabulary]. See `~/workspace/agent-artifacts/projects/<project-key>/agents/triage-labels.md`.

### Domain docs

[one-line summary of layout: "single-context" or "multi-context"]. See `~/workspace/agent-artifacts/projects/<project-key>/agents/domain.md`.

### Research notes

Save `/research` notes under `~/workspace/agent-artifacts/projects/<project-key>/research/`.
```

On GitLab, end the `### Issue tracker` summary with: "Write merge request (MR) descriptions with the `pr` skill."

Include the `### Triage labels` sub-block, and write `agents/triage-labels.md`, only when `triage` is installed and Section B ran. When it isn't, both are omitted.

When Section B ran on GitHub or GitLab, create each configured label the tracker lacks (`gh label create` / `glab label create`).

Write the external config files using the seed templates in this skill folder, substituting `<project-dir>` with `~/workspace/agent-artifacts/projects/<project-key>`:

- [issue-tracker-github.md](./issue-tracker-github.md): GitHub issue tracker
- [issue-tracker-gitlab.md](./issue-tracker-gitlab.md): GitLab issue tracker
- [issue-tracker-local.md](./issue-tracker-local.md): external local-markdown issue tracker
- [triage-labels.md](./triage-labels.md): label mapping (only if `triage` is installed)
- [domain.md](./domain.md): domain doc consumer rules + external layout

For "other" issue trackers, write `agents/issue-tracker.md` from scratch using the user's description.

If the user approved adding the global lookup rule, append this section to the chosen global instruction file(s) if not already present:

```markdown
## External agent artifacts

Before working in a git repository, derive `<project-key>` from `git remote -v` (`<owner>/<repo>`, or the repo directory name if there is no remote) and check if `~/workspace/agent-artifacts/projects/<project-key>/AGENTS.md` exists. If it does, read it and follow its `## Agent skills` paths for issue tracking, domain docs, glossaries, ADRs, scratch tickets, and research notes instead of writing those files inside the project repo.
```

### 5. Done

Tell the user the setup is complete and the project repository was left untouched. Mention:

- They can edit files under `~/workspace/agent-artifacts/projects/<project-key>/agents/` directly later; re-running this skill is only necessary after recloning (to confirm reuse) or if switching issue trackers.
- `~/workspace/agent-artifacts/` can be tracked in its own git repository so artifacts persist across machines and reclones.
- If their agent harness sandboxes filesystem writes outside the workspace, they should allow read/write access to `~/workspace/agent-artifacts/`.
