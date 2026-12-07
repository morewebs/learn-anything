# Learn Anything Workspace Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a clone-and-go learning workspace where an agent diagnoses the learner, teaches missing prerequisites, records memory continuously, and keeps resources and artifacts organized.

**Architecture:** A short root contract (`AGENTS.md` plus `CLAUDE.md`) points to a detailed teaching handbook in `Agent/`. Small state files under `Agent/` hold the learner, the prerequisite map, and the live position. `Daily/` holds one append-only note per day; `Resources/` holds user-owned source material; `Artifacts/` holds generated work. HTML Artifacts is vendored into both `.agents/skills` and `.claude/skills`.

**Tech Stack:** Markdown, Git, HTML Artifacts, and the `npx skills` CLI for updating the skill.

**Spec:** Chat design approved 2026-12-07; decisions summarized below.

## Implementation record

- Implemented inline on `codex/learning-workspace`. The repository started with no commits, so the review covered the full branch.
- HTML Artifacts is the sole bundled artifact skill. The pinned version includes 13 files per copy. The two copies were verified byte-for-byte and committed as regular files. Its upstream license is bundled under `licenses/` because the installer copies only the skill subdirectory.
- The question audit covers learning assessments, including open-ended checks with a sample answer and rubric. Conversational intake collects the learner's own answers. The worked key is available after an attempt or on request.

## Design Decisions

- **Approach B:** short root contract, detailed handbook, explicit state files.
- **Folder names:** `Resources`, `Agent`, `Daily`, `Artifacts`.
- **Index names:** `Resources/INDEX.md` and `Artifacts/INDEX.md`.
- **Agent files:** `About-The-Learner.md`, `How-To-Teach-Me.md`, `Prerequisite-Map.md`, `Where-We-Are.md`; freeform scratch in `Agent/Thinking/`.
- **Daily notes:** `Daily/YYYY-MM-DD.md`; today's note is continued if present, a new one is created on a new local date. `Daily/Daily-Note-Template.md` is never treated as a day.
- **First session:** 3–5 conversational questions, then a short adaptive diagnostic; summarize solid/missing/start here; write the state files; teach the first missing prerequisite in the same session.
- **Continuous memory:** the agent updates the relevant file as facts, gaps, decisions, and progress appear — before moving to the next topic, never only at session end. If the session stops abruptly, the files must already be current.
- **Question audit:** every generated question is solved, audited for flaws, fixed, and presented with an answer key.
- **Artifacts:** Use HTML Artifacts for single-file HTML explainers, visual notes, and practice pages. Save each page under `Artifacts/<what-it-is>/` and update `Artifacts/INDEX.md`.
- **Skill:** physical copies of `html-artifacts` in both skill directories, installed with `--copy`, with `skills-lock.json`.
- **README:** only “What this repo does”, “Quickstart”, and “Complete guide”.

## Global Constraints

- Exact folder names: `Resources`, `Agent`, `Daily`, `Artifacts`.
- Exact index names: `Resources/INDEX.md`, `Artifacts/INDEX.md`.
- `AGENTS.md`, `CLAUDE.md`, `README.md` keep those filenames; tools and humans look for them.
- `AGENTS.md` stays short (target under 90 lines); the detailed procedure lives in `Agent/How-To-Teach-Me.md`.
- `Resources/` is read-only for the agent except `Resources/INDEX.md`.
- Daily notes are append-only; earlier entries are never rewritten.
- Both copies of `html-artifacts` must be real directories under `.agents/skills` and `.claude/skills`.
- `README.md` has exactly three `##` sections.
- No push to the remote; commits stay local until the user reviews.

## Review Focus

- **Baseline skipped:** the agent starts teaching assumptions instead of asking. Covered by `Agent/How-To-Teach-Me.md` first-session steps and the AGENTS pointer.
- **Stale memory:** the agent records progress only at the end. Covered by the continuous-memory triggers in `AGENTS.md` and the handbook rule.
- **Resources mutated:** the agent edits source files. Covered by the read-only rule and the `Resources/INDEX.md` exception.
- **Daily history lost:** an existing day is overwritten. Covered by the append-only rule and the new-day rule.
- **Artifacts outside `Artifacts/`:** The root contract directs the agent to save each page in its own folder under `Artifacts/` and add it to the index.
- **One skill folder missing or symlinked:** a clone only works for one agent or breaks on Windows. Covered by file-count and link-type checks.
- **Unaudited questions:** wrong or ambiguous questions reach the learner. Covered by the question-audit checklist.
- **README drift:** marketing copy or extra top-level sections. Covered by the heading-count check.

## File Map

- Create: `AGENTS.md` — short root contract.
- Create: `CLAUDE.md` — imports `AGENTS.md`.
- Create: `README.md` — human guide, three top-level sections.
- Create: `Bundled-Skill-Licenses.md` and `licenses/html-artifacts/LICENSE` — attribution and license for the bundled skill.
- Create: `.gitignore` — OS, editor, and runtime noise.
- Create: `Resources/INDEX.md` — catalog of provided resources.
- Create: `Agent/About-The-Learner.md` — goals, level, baseline, preferences.
- Create: `Agent/How-To-Teach-Me.md` — detailed teaching and question-audit procedure.
- Create: `Agent/Prerequisite-Map.md` — destination, prerequisites, statuses, evidence.
- Create: `Agent/Where-We-Are.md` — current topic, next step, questions, review queue.
- Create: `Agent/Thinking/.gitkeep` — freeform scratch space.
- Create: `Daily/Daily-Note-Template.md` — template for a new day.
- Create: `Artifacts/INDEX.md` — catalog of artifacts.
- Generated: `.agents/skills/html-artifacts/**`, `.claude/skills/html-artifacts/**`.
- Generated: `skills-lock.json`.

---

### Task 1: Folder skeleton and indexes

**Files:**
- Create: `Resources/INDEX.md`
- Create: `Artifacts/INDEX.md`
- Create: `Agent/Thinking/.gitkeep`

**Interfaces:**
- Consumes: nothing.
- Produces: the exact directory paths and index headers used by every later task.

- [x] **Step 1: Create the directories**

Run:
```powershell
New-Item -ItemType Directory -Force Resources, Agent, Agent/Thinking, Daily, Artifacts | Out-Null
```

- [x] **Step 2: Write `Resources/INDEX.md`**

Content:
```markdown
# Resources Index

<!-- What this file is: the catalog of files in Resources/. The resource files themselves are read-only; update this index when a file is added. -->

| File | Type | What it is | Used? | Notes |
|------|------|------------|-------|-------|
```

- [x] **Step 3: Write `Artifacts/INDEX.md`**

Content:
```markdown
# Artifacts Index

<!-- What this file is: the catalog of artifacts. Add one row when an artifact is created. -->

| Date | Artifact | Type | Path | What it covers |
|------|----------|------|------|----------------|
```

- [x] **Step 4: Add the scratch placeholder**

Create `Agent/Thinking/.gitkeep` with no content.

- [x] **Step 5: Verify the skeleton**

Run:
```powershell
@('Resources/INDEX.md','Artifacts/INDEX.md','Agent/Thinking/.gitkeep') | ForEach-Object { "$_ = $(Test-Path $_)" }
```
Expected: all three lines say `True`.

- [x] **Step 6: Commit**

```powershell
git add Resources/INDEX.md Artifacts/INDEX.md Agent/Thinking/.gitkeep
git commit -m "chore: scaffold learning workspace folders"
```

---

### Task 2: Root agent contract

**Files:**
- Create: `AGENTS.md`
- Create: `CLAUDE.md`

**Interfaces:**
- Consumes: folder names and index paths from Task 1.
- Produces: the always-read rules every agent follows; later tasks assume these rules exist.

- [x] **Step 1: Write `AGENTS.md`**

Keep it under 90 lines. Required sections and content:

1. **Title and role.** “You are the learner's tutor and the maintainer of this workspace. Treat them as capable: a gap means a missing prerequisite, not a lack of intelligence.”
2. **At the start of every session.** Read `Agent/About-The-Learner.md`, `Agent/Prerequisite-Map.md`, `Agent/Where-We-Are.md`, and today's `Daily/YYYY-MM-DD.md`. If today's note is missing, create it from `Daily/Daily-Note-Template.md`; if it exists, continue it. If today's note is new, read the most recent previous daily note. If `About-The-Learner.md` says `Status: onboarding`, follow `Agent/How-To-Teach-Me.md` → First session before teaching.
3. **Memory while you teach.** Update the relevant file as soon as something changes, before moving to the next topic. Triggers:
   - new fact, goal, constraint, or preference → `Agent/About-The-Learner.md`
   - demonstrated strength, gap, or misconception → `Agent/Prerequisite-Map.md` and `Agent/Where-We-Are.md`
   - decision, next step, or review item → `Agent/Where-We-Are.md`
   - anything covered or practiced → today's `Daily/YYYY-MM-DD.md`
   - new resource → `Resources/INDEX.md`
   - new artifact → `Artifacts/INDEX.md`
   State: “If the session stopped now, these files must already be current. Do not defer memory writes to the end.”
4. **Teaching loop.** Teach one chunk at a time: explain plainly, work one example, have the learner do one, give feedback, and check they can use it. If they cannot, reteach a different way or add the missing prerequisite to the map. Move on only after a check.
5. **Questions.** Before presenting questions you wrote, follow `Agent/How-To-Teach-Me.md` → Question audit. Solve every question, fix every flaw, and include an answer key with worked solutions.
6. **Workspace rules.** `Resources/` belongs to the learner: read and cite it, write only `Resources/INDEX.md`. `Agent/` is memory and thinking space: keep the four files current, use `Agent/Thinking/` for scratch. `Daily/` is append-only: one file per local date named `YYYY-MM-DD.md`, keep earlier entries. `Artifacts/` is for things worth keeping: one folder per artifact named for what it is, update `Artifacts/INDEX.md`.
7. **Artifacts.** Use `html-artifacts` for a self-contained HTML explainer, visual note, or practice page. Save each page under `Artifacts/<what-it-is>/` and add a row to `Artifacts/INDEX.md`. Keep short answers in chat.
8. **Accuracy and tone.** Use `Resources/` first and cite it. Verify facts and calculations; say when unsure. Define terms, use concrete examples, and match the learner's level. Gaps are normal.

- [x] **Step 2: Write `CLAUDE.md`**

Content:
```markdown
# Claude Code

@AGENTS.md
```

- [x] **Step 3: Verify the contract**

Run:
```powershell
(Get-Content CLAUDE.md -Raw) -match '@AGENTS.md'
(Get-Content AGENTS.md).Count
Select-String -Path AGENTS.md -Pattern 'If the session stopped now','Question audit','Resources/INDEX.md' | Measure-Object | Select-Object -ExpandProperty Count
```
Expected: `True`; line count under 90; `3`.

- [x] **Step 4: Commit**

```powershell
git add AGENTS.md CLAUDE.md
git commit -m "docs: add root agent contract"
```

---

### Task 3: Agent memory files and teaching handbook

**Files:**
- Create: `Agent/About-The-Learner.md`
- Create: `Agent/How-To-Teach-Me.md`
- Create: `Agent/Prerequisite-Map.md`
- Create: `Agent/Where-We-Are.md`

**Interfaces:**
- Consumes: the rules in `AGENTS.md`.
- Produces: the state formats and the first-session/question-audit procedure referenced by the root contract.

- [x] **Step 1: Write `Agent/About-The-Learner.md`**

Content:
```markdown
# About the Learner

<!-- What this file is: who the learner is, what they want, and what they already know. Update it whenever a fact about the learner changes. -->

Status: onboarding

## Goal

## Subject, level, and curriculum

## Deadline

## When I last studied

## Baseline

### Solid

### Missing

### Not sure yet

## How I learn best

## Other notes
```

- [x] **Step 2: Write `Agent/Prerequisite-Map.md`**

Content:
```markdown
# Prerequisite Map

<!-- What this file is: the path from what the learner knows to the goal, in teaching order. Update status and evidence as they demonstrate it. -->

## Destination

## Map

| # | Topic | Requires | Status | Evidence |
|---|-------|----------|--------|----------|
| 1 | | | not started | |

Statuses: `not started`, `learning`, `needs review`, `solid`.
```

- [x] **Step 3: Write `Agent/Where-We-Are.md`**

Content:
```markdown
# Where We Are

<!-- What this file is: the live state between sessions. Overwrite it as the session moves so the next session can start immediately. -->

Last updated: YYYY-MM-DD HH:MM

## Current topic

## Next step

## Open questions

## Review queue

## Current misconceptions
```

- [x] **Step 4: Write `Agent/How-To-Teach-Me.md`**

Required sections and content:

1. **Purpose comment.** “What this file is: the detailed teaching procedure. Read First session when `About-The-Learner.md` says `Status: onboarding`; read Question audit before writing questions.”
2. **First session.**
   - Ask 3–5 conversational questions, one at a time: what they want to learn and why, deadline, when they last studied, what feels familiar, how they like to learn.
   - Ask about curriculum/exam board and target date when relevant.
   - Run a short adaptive diagnostic: 5–10 questions, starting below the target level. Make it easier if they struggle, harder if they breeze through. Frame it as finding the starting point; “I don't know” is useful information.
   - Summarize: “Solid / Missing / Start here.” Invite corrections.
   - Fill `About-The-Learner.md`, `Prerequisite-Map.md`, `Where-We-Are.md`, and today's daily note. Change `Status` to `active`.
   - Teach the first missing prerequisite in this same session. Do not stop at a plan.
3. **Every session.**
   - Warm up with 2–3 retrieval questions from the review queue.
   - Teach one chunk: plain explanation, one worked example, one learner attempt, feedback.
   - Check understanding by asking the learner to explain or apply it; add evidence to the map.
   - If a gap appears, add it to the map and teach it before pushing ahead.
   - Stop when the learner is tired or frustrated; summarize and set the next step.
4. **Continuous memory.** The triggers are in `AGENTS.md`. Apply them before moving to the next topic. Batch writes within a turn, but never finish a turn with a memory change still unrecorded when it affects the next step. If the session stops now, the files must be current.
5. **Question audit.** Before presenting questions:
   - Write the answer key and a worked solution for every question.
   - Check each question for: one unambiguous correct answer (or an explicitly labeled multi-select); all information present; correct units, notation, and significant figures; no trick wording or double negatives; distractors that reflect real misconceptions; a difficulty spread of recall, application, and stretch; alignment with the curriculum and what has been taught.
   - Fix every flaw and re-solve. Drop a question you cannot fix.
   - Present the questions; keep the key separate until the learner answers, unless they ask for it.
   - When checking answers, explain the mistake and update the map and daily note.
6. **Tone.** Treat the learner as capable. Define terms and use concrete examples. Ask before reteaching something they may already know. Never imply they should already know something. Keep explanations short enough to use.

- [x] **Step 5: Verify the memory files**

Run:
```powershell
@(
  'Agent/About-The-Learner.md',
  'Agent/How-To-Teach-Me.md',
  'Agent/Prerequisite-Map.md',
  'Agent/Where-We-Are.md'
) | ForEach-Object { "$_ = $(Test-Path $_)" }
Select-String -Path Agent/How-To-Teach-Me.md -Pattern '^## First session$','^## Question audit$','^## Continuous memory$','^5\. Teach the first missing prerequisite' | Measure-Object | Select-Object -ExpandProperty Count
```
Expected: four `True` lines; count `4`.

- [x] **Step 6: Commit**

```powershell
git add Agent/About-The-Learner.md Agent/How-To-Teach-Me.md Agent/Prerequisite-Map.md Agent/Where-We-Are.md
git commit -m "docs: add learner state files and teaching handbook"
```

---

### Task 4: Daily note template

**Files:**
- Create: `Daily/Daily-Note-Template.md`

**Interfaces:**
- Consumes: the daily rules in `AGENTS.md`.
- Produces: the exact structure for every `Daily/YYYY-MM-DD.md` note.

- [x] **Step 1: Write the template**

Content:
```markdown
# YYYY-MM-DD

## Focus

## Covered

## What clicked

## Shaky / questions

## Practice

## Next

## Artifacts
```

- [x] **Step 2: Verify**

Run:
```powershell
Select-String -Path Daily/Daily-Note-Template.md -Pattern '^## ' | ForEach-Object { $_.Line }
```
Expected: seven section lines, ending with `## Artifacts`.

- [x] **Step 3: Commit**

```powershell
git add Daily/Daily-Note-Template.md
git commit -m "docs: add daily note template"
```

---

### Task 5: README, licenses, and ignore rules

**Files:**
- Create: `README.md`
- Create: `Bundled-Skill-Licenses.md`
- Create: `.gitignore`

**Interfaces:**
- Consumes: the folder and file names from Tasks 1–4.
- Produces: the human guide and repository hygiene rules.

- [x] **Step 1: Write `README.md`**

Required top-level sections, exactly three:
1. **What this repo does.** A learning workspace for one person and an AI agent. The learner puts source material in `Resources/` and states a goal. The agent finds the baseline, teaches missing prerequisites, keeps a daily record, and saves useful outputs in `Artifacts/`.
2. **Quickstart.** Clone; open the folder in an agent that reads `AGENTS.md` or `CLAUDE.md`; state the goal, level, and how long since studying; put books, PDFs, notes, or links in `Resources/`; the agent asks a few questions, writes the baseline and plan, and starts teaching. Note that HTML Artifacts is already installed in `.agents/skills` and `.claude/skills`.
3. **Complete guide.** Include the folders, the first session, a normal session, daily notes, questions and the audit, artifacts, resources, memory files, updating HTML Artifacts, and privacy and Git.

Rules for the prose: direct, plain, no marketing language, no badges, no feature lists. Use examples such as 12th-grade chemistry and a six-month gap.

- [x] **Step 2: Write `Bundled-Skill-Licenses.md`**

Content:
```markdown
# Bundled Skill Licenses

This repository bundles unmodified copies of **html-artifacts**, licensed under Apache-2.0. Copyright 2026 Greg (dogum). [Upstream repository](https://github.com/dogum/html-artifacts) · [License](licenses/html-artifacts/LICENSE)
```

- [x] **Step 3: Write `.gitignore`**

Content:
```gitignore
# OS
.DS_Store
Thumbs.db

# Editors
.vscode/
.idea/
.claude/settings.local.json

# Node
node_modules/

# Logs
*.log
```

- [x] **Step 4: Verify README shape**

Run:
```powershell
Select-String -Path README.md -Pattern '^## ' | ForEach-Object { $_.Line }
Select-String -Path README.md -Pattern '^## ' | Measure-Object | Select-Object -ExpandProperty Count
```
Expected: exactly three lines: `## What this repo does`, `## Quickstart`, `## Complete guide`; count `3`.

- [x] **Step 5: Commit**

```powershell
git add README.md Bundled-Skill-Licenses.md .gitignore
git commit -m "docs: add README, licenses, and ignore rules"
```

---

### Task 6: Install HTML Artifacts into both skill folders

**Files:**
- Generated: `.agents/skills/html-artifacts/**`
- Generated: `.claude/skills/html-artifacts/**`
- Generated: `skills-lock.json`

**Interfaces:**
- Consumes: the root folders and `.gitignore`.
- Produces: a discoverable HTML Artifacts skill for Claude Code (`.claude/skills`) and agents that read `.agents/skills`.

- [x] **Step 1: Install HTML Artifacts**

Run:
```powershell
npx.cmd -y skills add dogum/html-artifacts --skill html-artifacts -a claude-code -a opencode --copy -y
```
Expected: success, with the skill in both skill directories.

- [x] **Step 2: Verify both copies are real directories with equal file counts**

Run:
```powershell
$copies = '.agents/skills/html-artifacts', '.claude/skills/html-artifacts'
Get-Item $copies | Select-Object FullName, LinkType
$copies | ForEach-Object { (Get-ChildItem $_ -Recurse -File).Count }
git diff --no-index --quiet -- @copies
```
Expected: equal file counts, empty `LinkType` for each directory, and Git exit code `0`. The pinned version installed 13 files per copy.

- [x] **Step 3: Verify the lockfile**

Run:
```powershell
Get-Content skills-lock.json -Raw | ConvertFrom-Json | ConvertTo-Json -Depth 8
```
Expected: a single entry for `html-artifacts` in copy mode.

- [x] **Step 4: Check that the installer did not ignore the copies**

Run:
```powershell
git check-ignore --no-index .agents/skills/html-artifacts/SKILL.md .claude/skills/html-artifacts/SKILL.md
```
Expected: no output. If either path is ignored, remove the added rule from `.gitignore`.

- [x] **Step 5: Commit**

```powershell
git add .agents/skills/html-artifacts .claude/skills/html-artifacts skills-lock.json
git commit -m "chore: vendor html-artifacts"
```

---

### Task 7: Verify the workspace

- [x] **Step 1: Verify the final tree**

Run:
```powershell
Get-ChildItem -Force | Select-Object Mode, Name
Get-ChildItem Agent, Daily, Resources, Artifacts -File | Select-Object DirectoryName, Name
```
Expected: the four top-level folders, the root files, the Agent state files, the daily template, both index files, and both skill directories.

- [x] **Step 2: Re-run the contract checks**

Run:
```powershell
(Get-Content CLAUDE.md -Raw) -match '@AGENTS.md'
(Select-String -Path README.md -Pattern '^## ' | Measure-Object).Count
(Test-Path .agents/skills/html-artifacts/SKILL.md) -and (Test-Path .claude/skills/html-artifacts/SKILL.md)
```
Expected: `True`, `3`, `True`.

- [x] **Step 3: Review the diff**

Run:
```powershell
git status --short
git diff --stat
```
Expected: only the intended files; no secrets, no personal resources, no symlinks.

---

## Completion Criteria

- All four folders exist and are tracked by at least one file.
- `AGENTS.md` is short, points to the handbook, and contains the continuous-memory triggers.
- `CLAUDE.md` imports `AGENTS.md`.
- The first-session procedure and question audit are present in `Agent/How-To-Teach-Me.md`.
- `Resources/INDEX.md` and `Artifacts/INDEX.md` exist.
- HTML Artifacts is present in both skill folders as real directories.
- `AGENTS.md` directs the tutor to keep each HTML artifact under `Artifacts/` and update its index.
- README has exactly three top-level sections and no marketing.
- `git status` shows only intended files.
