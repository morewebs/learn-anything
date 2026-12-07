# Learn Anything

## What this repo does

This is a learning workspace for one learner and an AI tutor. Put books, PDFs, or notes in `Resources/` and tell the tutor what you want to learn. The tutor finds your starting point, teaches any missing prerequisites, records progress in `Daily/`, and saves material worth revisiting in `Artifacts/`.

## Quickstart

1. Clone the repository and open its folder in an agent that reads `AGENTS.md` or `CLAUDE.md`.

   ```sh
   git clone https://github.com/morewebs/learn-anything.git
   cd learn-anything
   ```

2. Put any books, PDFs, notes, or a Markdown file of links in `Resources/`.
3. Tell the tutor your goal, target level, and when you last studied. For example, “I want to get back to 12th-grade chemistry. I last studied it six months ago, and I want to be able to solve stoichiometry problems.”
4. Answer a few questions and try the short diagnostic. The tutor records your starting point and begins teaching in the same session.

The `html-artifacts` skill is included in `.agents/skills/` and `.claude/skills/`.

## Complete guide

### Folders

| Folder | What goes there |
| --- | --- |
| `Resources/` | Your source material and its catalog |
| `Agent/` | Learner profile, teaching instructions, and learning state |
| `Daily/` | One learning note per local day |
| `Artifacts/` | Saved study materials and their catalog |

### First session

The tutor asks about your goal, timing, and what you remember. The diagnostic starts below your target level and adapts to your answers. The tutor tells you what looks solid, what needs work, and where to start. Correct anything it misunderstood. It records the baseline and begins with the first missing prerequisite.

### A normal session

Ask the tutor to continue. It picks up from the saved next step and warms up with a few review questions when there are topics in the queue. For each new idea, it explains the idea, works an example, and asks you to try one before moving on.

### Daily notes

The tutor creates `Daily/YYYY-MM-DD.md` from [the template](Daily/Daily-Note-Template.md) on the first session of each local day. A later session that day adds to the same note. Earlier entries stay intact. The note captures what you covered, what clicked, what needs work, and what comes next.

### Questions and the audit

The tutor checks every learning question it writes before showing it to you. It works through questions with fixed answers and prepares sample answers and criteria for open-ended questions. It fixes or drops flawed questions and shares the key or feedback after your attempt or on request.

### Artifacts

Ask for a self-contained HTML explainer, visual note, or interactive practice page. The tutor uses `html-artifacts`, saves the page in its own named folder under `Artifacts/`, and adds it to [the artifacts index](Artifacts/INDEX.md).

### Resources

Drop new sources in `Resources/` and tell the tutor if there is a chapter or file you want to use. The tutor uses and cites your sources first. It updates [the resources index](Resources/INDEX.md) and leaves the source files intact.

### Memory files

[About the Learner](Agent/About-The-Learner.md) records your goals, baseline, and preferences. [Prerequisite Map](Agent/Prerequisite-Map.md) tracks the teaching order and the evidence for each topic’s status. [Where We Are](Agent/Where-We-Are.md) records the current topic, next step, and review queue. The tutor updates these as you work so you can resume after an interruption. [How to Teach Me](Agent/How-To-Teach-Me.md) describes the teaching procedure, and `Agent/Thinking/` is scratch space.

### Updating HTML Artifacts

Run this command from the repository root to refresh the bundled skill. The Skills CLI requires Node.js 22.20 or later. In Windows PowerShell, use `npx.cmd` if `npx` is blocked.

```sh
npx -y skills add dogum/html-artifacts --skill html-artifacts -a claude-code -a opencode --copy -y
```

Check that both skill directories contain the updated physical copies, and review them and `skills-lock.json` together before committing. Refresh the bundled license if it changed upstream. [Bundled Skill Licenses](Bundled-Skill-Licenses.md)

### Privacy and Git

Resources, daily notes, learner state, and artifacts can include private or copyrighted material. Add untracked personal files to `.git/info/exclude` to hide them from your local Git status. The learner profile, other state files, and indexes are already tracked. Review changes to those tracked learner files before staging, and check what you are sharing before you push.
