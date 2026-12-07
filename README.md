# Learn Anything

## What this repo does

Learn Anything is a workspace for studying with an AI tutor. Tell it what you want to learn and how long it’s been since you studied. It asks a few questions to find your starting point, helps you fill in gaps, and keeps track of where to pick up next time.

## Quickstart

1. [Download the workspace](https://github.com/morewebs/learn-anything/archive/refs/heads/main.zip) and unzip it.
2. Open the unzipped folder in Codex or Claude Code and start a chat.
3. Tell the tutor what you want to learn. Try “I’m in 12th grade and haven’t studied chemistry in six months. I don’t know what molar mass is. Help me work out where to start.”
4. Answer a few short questions so the tutor can start the first lesson at the right level. If you have books, PDFs, or notes you want to use, drop them in `Resources/`.

## Complete guide

### Folders

| Folder | What you’ll find there |
| --- | --- |
| `Resources/` | Books, PDFs, notes, and links you want to study from |
| `Daily/` | A dated record of what you studied and what comes next |
| `Artifacts/` | Study guides, diagrams, and practice pages the tutor makes for you |
| `Agent/` | The goals and progress your tutor uses to pick up where you left off |

### Start at your level

Share your goal, what feels unfamiliar, and any deadline. The tutor will ask a few questions to see what you remember and which earlier ideas will help you move forward. If you already understand something, say so. If an explanation goes too fast, ask for a smaller step or a worked example.

### Study from your own materials

Add files to `Resources/` and point the tutor to what you want to cover. Try “Use chapter 3 of the chemistry textbook I added. Explain the first worked example and tell me which page to follow.”

### Ask for practice or a study aid

Try “Give me three molar mass problems, one at a time, and explain any mistakes after I answer.” The tutor checks the questions before sharing them. You can also ask for something to revisit, such as a visual guide or an interactive practice page. Open the saved page from `Artifacts/` in your browser.

### Pick up where you left off

Open the same workspace and say “Let’s continue” or “Give me a five-minute review before we move on.” The tutor uses your saved progress to resume, adds to today’s note if there is one, and starts a new note on the next study day. You can open `Daily/` anytime to see what you covered or ask the tutor what to review next.
