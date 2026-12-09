# Skills For Real Engineers

Small, composable agent skills for real software engineering, not vibe coding. They work across harnesses (Claude Code, OpenCode, Codex, Cursor, Gemini CLI, and more) and any model.

Originally created by **Matt Pocock** ([mattpocock/skills](https://github.com/mattpocock/skills) · [aihero.dev](https://www.aihero.dev)), customized here with external artifact storage, renamed entry points, and direct project installation. See [Credits](#credits) below.

## What's Different in This Fork

- **External or In-Repo Artifact Storage (`/setup-external-skills` vs `/setup-skills`):** Choose per project whether glossaries, ADRs, scratch tickets, and research notes live inside the repository or externally under `~/workspace/agent-artifacts/projects/<owner>/<repo>/` via a global lookup rule. External mode leaves target repositories completely clean and preserves your artifacts if you delete and reclone a repo.
- **Renamed Entry Points:** `ask-dev` (router), `interview-me`, `interview-with-docs`, and `setup-skills`.
- **Direct Installation Only:** Plugin manifests and `in-progress/` experimental skills have been removed in favor of direct project installs (`npx skills`), Gemini CLI bucket installs, or local harness symlinks (`scripts/link-skills.sh`).

## Quick Start

### 1. Install the skills

<details>
<summary><strong>Claude Code, Codex, Cursor, OpenCode, and other agents</strong></summary>

```bash
npx skills@latest add ckesplin/skills -a <agent>  # claude-code, codex, cursor, opencode, devin, windsurf, amp, pi; omit -a to choose
```

When the installer asks which skills to take, include `setup-skills` or `setup-external-skills`. To update, run `npx skills@latest update`, and re-run `add` to pick up new skills.

</details>

<details>
<summary><strong>Gemini CLI</strong></summary>

```bash
gemini skills install https://github.com/ckesplin/skills.git --path skills/engineering
gemini skills install https://github.com/ckesplin/skills.git --path skills/productivity
```

Re-run both commands to update.

</details>

<details>
<summary><strong>Local clone (symlinked across harnesses)</strong></summary>

Clone this repository once on your machine and run:

```bash
./scripts/link-skills.sh
```

This symlinks every active skill into `~/.claude/skills` and `~/.agents/skills` and generates OpenCode `/slash` command wrappers in `~/.config/opencode/commands`, so a `git pull` keeps all harnesses current (re-run after adding, removing, or renaming a skill).

</details>

### 2. Configure a project (pick one per repo)

Run one of these once per repository before using the engineering workflow skills (never both on the same repo):

- **`/setup-external-skills`** (keeps project repos untouched): Stores config, `GLOSSARY.md`, ADRs, local scratch tickets, and `/research` notes under `~/workspace/agent-artifacts/projects/<owner>/<repo>/` and wires them via a one-time `## External agent artifacts` rule in your global instruction file (`~/.claude/CLAUDE.md`, `~/.config/opencode/AGENTS.md`, etc.). If you delete and reclone the project repo later, running `/setup-external-skills` detects and reuses your existing external folder. You can also track `~/workspace/agent-artifacts/` in its own private git repo.
- **`/setup-skills`** (committed in-repo artifacts): Writes `docs/agents/` and an `## Agent skills` section to `CLAUDE.md` or `AGENTS.md`, with `GLOSSARY.md`, `docs/adr/`, and `.scratch/` stored inside the project repo.

Both ask up to three questions:

1. Where issues live (GitHub, GitLab, local markdown, or any custom tracker you describe).
2. What triage label strings map to the five canonical triage roles (if `triage` is installed).
3. Whether the repo uses a single domain context or multiple bounded contexts.

### 3. Start building (or ask `/ask-dev`)

Not sure which skill fits your situation? Run **`/ask-dev`** and describe what you are trying to do. It routes you to the right flow.

The main **idea → ship** flow:

```text
/interview-with-docs → /to-spec → /to-tickets → /implement (or /implement-spec) → /code-review → /retro
```

## Why These Skills Exist

Approaches like GSD, BMAD, and Spec-Kit try to help by owning the whole process, which takes away your control and makes process bugs hard to fix. These skills target four recurring failure modes in agentic coding while staying small, editable, and composable.

### #1: The Agent Didn't Do What I Want

> "No-one knows exactly what they want"
>
> David Thomas & Andrew Hunt, [The Pragmatic Programmer](https://www.amazon.co.uk/Pragmatic-Programmer-Anniversary-Journey-Mastery/dp/B0833F1T3V)

**The Problem:** Misalignment. You think the agent knows what you want, then see what it built and realize it misunderstood the requirements.

**The Fix:** Start with a structured interview so the agent resolves open branches of the design tree with you before writing code:

- [`/interview-me`](./skills/productivity/interview-me/SKILL.md): stateless interview for plans, writing, or non-code decisions.
- [`/interview-with-docs`](./skills/engineering/interview-with-docs/SKILL.md): the same interview paired with [`domain-modeling`](./skills/engineering/domain-modeling/SKILL.md), updating `GLOSSARY.md` and ADRs inline as decisions settle.

### #2: The Agent Is Way Too Verbose

> With a ubiquitous language, conversations among developers and expressions of the code are all derived from the same domain model.
>
> Eric Evans, [Domain-Driven-Design](https://www.amazon.co.uk/Domain-Driven-Design-Tackling-Complexity-Software/dp/0321125215)

**The Problem:** Without shared terminology, agents guess jargon and use 20 words where 1 will do.

**The Fix:** A concise `GLOSSARY.md` that gives both you and the agent one shared vocabulary.

<details>
<summary>Example</summary>

- **BEFORE:** "There's a problem when a lesson inside a section of a course is made 'real' (i.e. given a spot in the file system)"
- **AFTER:** "There's a problem with the materialization cascade"

</details>

Built into [`/interview-with-docs`](./skills/engineering/interview-with-docs/SKILL.md) (and [`/domain-modeling`](./skills/engineering/domain-modeling/SKILL.md)), this keeps variable names, files, specs, and conversations concise and consistent across sessions.

### #3: The Code Doesn't Work

> "Always take small, deliberate steps. The rate of feedback is your speed limit. Never take on a task that’s too big."
>
> David Thomas & Andrew Hunt, [The Pragmatic Programmer](https://www.amazon.co.uk/Pragmatic-Programmer-Anniversary-Journey-Mastery/dp/B0833F1T3V)

**The Problem:** Even with clear alignment, agents fly blind without tight feedback loops.

**The Fix:**

- [`/tdd`](./skills/engineering/tdd/SKILL.md): red-green development one vertical slice at a time, testing through agreed seams.
- [`/diagnosing-bugs`](./skills/engineering/diagnosing-bugs/SKILL.md): disciplined diagnosis loop for hard bugs and regressions (red repro → minimise → hypothesise → instrument → fix → regression test).

### #4: We Built A Ball Of Mud

> "Invest in the design of the system _every day_."
>
> Kent Beck, [Extreme Programming Explained](https://www.amazon.co.uk/Extreme-Programming-Explained-Embrace-Change/dp/0321278658)

> "The best modules are deep. They allow a lot of functionality to be accessed through a simple interface."
>
> John Ousterhout, [A Philosophy Of Software Design](https://www.amazon.co.uk/Philosophy-Software-Design-2nd/dp/173210221X)

**The Problem:** Fast code generation accelerates software entropy.

**The Fix:** Design discipline is woven through the flow: [`/to-spec`](./skills/engineering/to-spec/SKILL.md) checks module seams upfront, [`/codebase-design`](./skills/engineering/codebase-design/SKILL.md) supplies the deep-module vocabulary, and [`/improve-codebase-architecture`](./skills/engineering/improve-codebase-architecture/SKILL.md) surveys active parts of the codebase for deepening candidates and presents them in a visual HTML report.

## Reference

Skills split on one axis: who can invoke them. **User-invoked** skills are reachable only when you type them (e.g. `/interview-me`); their job is to orchestrate. **Model-invoked** skills can be invoked by you _or_ reached for automatically by the agent when the task fits; they hold the reusable discipline. A user-invoked skill may invoke model-invoked skills, but never another user-invoked one.

### Engineering

Skills for daily code work.

**User-invoked**

- **[ask-dev](./skills/engineering/ask-dev/SKILL.md)**: Ask which skill or flow fits your situation. A router over the user-invoked skills in this repo.
- **[interview-with-docs](./skills/engineering/interview-with-docs/SKILL.md)**: Grilling session that also builds your project's domain model, sharpening terminology and updating `GLOSSARY.md` and ADRs inline.
- **[triage](./skills/engineering/triage/SKILL.md)**: Move issues through a state machine of triage roles.
- **[improve-codebase-architecture](./skills/engineering/improve-codebase-architecture/SKILL.md)**: Scan a codebase for deepening opportunities, present them as a visual HTML report, then grill through whichever one you pick.
- **[setup-skills](./skills/engineering/setup-skills/SKILL.md)**: Configure this repo for the engineering skills (issue tracker, triage labels, domain doc layout) with committed in-repo artifacts. Run once per repo before using the other engineering skills.
- **[setup-external-skills](./skills/engineering/setup-external-skills/SKILL.md)**: Configure this repo for the engineering skills with external artifact storage under `~/workspace/agent-artifacts/`, leaving the project repository untouched.
- **[to-spec](./skills/engineering/to-spec/SKILL.md)**: Turn the current conversation into a spec and publish it to the issue tracker. No interview, just synthesizes what you've already discussed.
- **[to-tickets](./skills/engineering/to-tickets/SKILL.md)**: Break any plan, spec, or conversation into a set of tracer-bullet tickets, each declaring its blocking edges, written as text in a local file, or as native blocking links on a real tracker.
- **[implement](./skills/engineering/implement/SKILL.md)**: Build the work described by a spec or set of tickets, driving `/tdd` at pre-agreed seams and closing out with `/code-review` before committing.
- **[implement-spec](./skills/engineering/implement-spec/SKILL.md)**: Implement a whole spec on one integration branch. Works the tickets as a task graph, running implementer subagents across the ready frontier for maximum concurrency, then closes out with `/code-review`.
- **[wayfinder](./skills/engineering/wayfinder/SKILL.md)**: Plan a huge chunk of work, more than one agent session can hold, as a shared map of decision tickets on the issue tracker, and resolve them one at a time until the way to the destination is clear.
- **[retro](./skills/engineering/retro/SKILL.md)**: Suggest improvements to the coding agent's environment (navigation, automated checks, coding standards, steering files, tooling) after a session, most severe first.

**Model-invoked**

- **[prototype](./skills/engineering/prototype/SKILL.md)**: Build a throwaway prototype to answer a design question, either a single shareable HTML file for state/logic questions, or several radically different UI variations toggleable from one route.
- **[diagnosing-bugs](./skills/engineering/diagnosing-bugs/SKILL.md)**: Disciplined diagnosis loop for hard bugs and performance regressions: build a feedback loop that goes red on this bug → minimise → hypothesise → instrument → fix → regression-test.
- **[research](./skills/engineering/research/SKILL.md)**: Investigate a question against high-trust primary sources and capture the findings as a cited Markdown file in the configured research directory (or the repo), run as a background agent.
- **[tdd](./skills/engineering/tdd/SKILL.md)**: Test-driven development with a red-green-refactor loop. Builds features or fixes bugs one vertical slice at a time.
- **[domain-modeling](./skills/engineering/domain-modeling/SKILL.md)**: Actively build and sharpen a project's domain model: challenge terms against the glossary, stress-test with edge-case scenarios, and update `GLOSSARY.md` and ADRs inline.
- **[codebase-design](./skills/engineering/codebase-design/SKILL.md)**: Shared discipline and vocabulary for designing deep modules: a lot of behaviour behind a small interface, placed at a clean seam, testable through that interface.
- **[code-review](./skills/engineering/code-review/SKILL.md)**: Two-axis review of the diff since a fixed point: **Standards** (does it follow the repo's coding standards, plus a Fowler smell baseline?) and **Spec** (does it faithfully implement the originating issue/spec?), run as parallel sub-agents so neither pollutes the other.
- **[pr](./skills/engineering/pr/SKILL.md)**: The shape a pull request body should take: a summary as the smallest visual that makes the change clear, before/after evidence that it works, and a merge-danger call (one-way or two-way door, plus blast radius).
- **[wizard](./skills/engineering/wizard/SKILL.md)**: Generate an interactive bash wizard that walks a human through steps only they can perform: provisioning infrastructure, setting up credentials or CI secrets, walking an unfamiliar third-party dashboard, or running a one-off migration or cutover.

### Productivity

General workflow tools, not code-specific.

**User-invoked**

- **[interview-me](./skills/productivity/interview-me/SKILL.md)**: Get relentlessly interviewed about a plan or design until every branch of the design tree is resolved.
- **[handoff](./skills/productivity/handoff/SKILL.md)**: Compact the current conversation into a handoff document so another agent can continue the work.
- **[teach](./skills/productivity/teach/SKILL.md)**: Teach the user a new skill or concept over multiple sessions, using the current directory as a stateful teaching workspace.
- **[to-questionnaire](./skills/productivity/to-questionnaire/SKILL.md)**: Turn a decision you can't answer alone into a Markdown questionnaire for the one person who can, filled in async, or together over a meeting. It grills you about the send (who it's for, what you need back), not the subject.
- **[wait-what](./skills/productivity/wait-what/SKILL.md)**: Fire this the moment a message doesn't land. The agent re-pitches it with the context you're missing, in plain English, using your `GLOSSARY.md` vocabulary.

**Model-invoked**

- **[grilling](./skills/productivity/grilling/SKILL.md)**: Interview the user relentlessly about a plan, decision, or idea until every branch of the design tree is resolved. The reusable interview primitive behind `interview-me`, `interview-with-docs`, `triage`, `wayfinder` and `improve-codebase-architecture`.
- **[writing-for-agents](./skills/productivity/writing-for-agents/SKILL.md)**: Writing documents for agents: skills, AGENTS.md/CLAUDE.md, and any doc an agent reaches by a pointer.

## Credits

This skillset is based on the original work of **Matt Pocock**:

- **Original repository:** [mattpocock/skills](https://github.com/mattpocock/skills)
- **Website:** [AI Hero](https://www.aihero.dev)
- **Newsletter:** [AI Hero Skills Newsletter](https://www.aihero.dev/s/skills-newsletter)
