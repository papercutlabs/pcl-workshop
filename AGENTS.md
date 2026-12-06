# Repository maintainer instructions

This repository is Papercut Labs' workshop kit for non-technical participants using the Claude desktop app. Percy owns repository maintenance. Work here changes the shared kit that participants download.

## Read before editing

1. Read `README.md` for the participant setup procedure and installation paths.
2. Read root `CLAUDE.md` for the instructions installed into a participant's working folder.
3. Read the affected files under `.agents/skills/` for the behavior participants invoke.

Root `CLAUDE.md` addresses Claude working with a participant. This `AGENTS.md` addresses agents maintaining the source repository. Keep repository maintenance instructions here and participant instructions in `CLAUDE.md`.

## Installation boundary

The README is the setup entry point. Its published prompt reads the README from the `master` branch. Setup clones the repository into `/tmp/pcl-workshop-src`, copies the four skill folders from `.agents/skills/` to `~/.claude/skills/`, and copies root `CLAUDE.md` into the participant's selected working folder. Existing participant `CLAUDE.md` content requires their choice to replace or merge it.

`AGENTS.md` and `test-runs/` are repository material; the documented setup does not copy them into the participant's project. Keep this boundary when changing setup. Do not run the installation commands against a maintainer's home or global skills folder just to check a documentation change.

## Content conventions

1. Keep participant language concrete and understandable without technical knowledge. Propose something they can react to and inspect a real example of their work.
2. Keep root `CLAUDE.md` short and free of participant business context. Facts, preferences and decisions go to Claude's memory. Repeatable procedures become skills through skill-creator.
3. Each shipped skill lives at `.agents/skills/<name>/SKILL.md` with YAML `name` and `description` fields. The description states when the skill applies; its body states the outcome and the behavior needed to reach it.
4. Preserve the current workshop sequence: `/interview` writes `problem-brief.md` and continues to `/solutioning`; `/solutioning` writes `plan-brief.md` and agrees 3 to 5 concrete checks before building; the build follows the plan; `/retro` saves learnings to memory or reusable skills. `/give-feedback` handles corrections during the work and saves the agreed fix.
5. Keep the four shipped skill names and their references consistent across `README.md`, root `CLAUDE.md`, and `.agents/skills/` when changing them. Preserve the README's fresh-session handoff after installation; setup stops before starting `/interview`.
6. Preserve the existing test-run inputs, outputs and transcripts as evidence of the run they describe. Add evidence for a new run separately rather than rewriting a previous result.

## Checks for a change

There is no declared automated test command or CI configuration in this checkout. Use checks appropriate to the files changed and report what was actually exercised.

1. Run `git diff --check` and inspect `git diff` plus `git status --short`. Check new, untracked files separately because `git diff` does not show their contents.
2. For instruction or skill changes, compare the affected behavior with the README and root `CLAUDE.md`. Check referenced current paths and skill frontmatter. Do not treat the retained test packet as the current specification.
3. For setup changes, exercise the changed copy and folder-selection behavior in an isolated participant environment. Verify that root `CLAUDE.md` reaches the selected folder and the four skills reach the isolated global skills directory. Exercise the existing-file choice if affected. A real Claude desktop session is needed to establish that a fresh session picks up the installed instructions and skills; file existence alone proves only placement.
4. For skill behavior changes, exercise the affected participant flow and retain the prompt, response, resulting files, and any unresolved behavior. The May test packet establishes only what its recorded Claude Code run exercised.

`test-runs/2026-05-20-final-debrief-skill/` records a previous `/debrief` experiment. Its references to `.agents/skills/debrief/SKILL.md`, `templates/workshop-AGENTS.md`, and `techniques/` describe files that are absent from the current kit. Its copied participant instructions also differ from root `CLAUDE.md`. Read it as historical evidence, not as an installation recipe or a reason to restore those files.
