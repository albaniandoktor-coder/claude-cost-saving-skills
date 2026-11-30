# Two cost-saving skills for Claude

Two skills for Claude (Claude Code and the Claude apps) that cut the cost of long sessions on large projects without lowering the quality of the answers.

| Skill | What it does |
|---|---|
| [`project-map`](skills/project-map) | Keeps a map of a project (`PROJECT-MAP.md`) that a small script refreshes from the files on disk. Claude prints a brief form of it in one call instead of exploring the folder again every session, and pulls any note in full with `--find`, so the cost stays flat as the notes grow. |
| [`smart-delegation`](skills/smart-delegation) | Splits each request into parts and gives each part to whatever does it best: a script for anything a rule can check, Haiku for locating and running checks, Sonnet for transcription and work to a spec, Opus for bulky self-contained reasoning, and the top model for judgment, design, the final check and the final answer. |

They work well together: `smart-delegation` tells helpers to start from the map, so they do not explore either.

## Install

**Claude Code:** copy the skill folders into `~/.claude/skills/` (all projects) or `.claude/skills/` inside one project.

```
git clone https://github.com/albaniandoktor-coder/claude-cost-saving-skills.git
cp -r claude-cost-saving-skills/skills/project-map claude-cost-saving-skills/skills/smart-delegation ~/.claude/skills/
```

**Claude apps:** zip a skill's folder and add it as a skill in your settings.

## Using project-map

Copy `skills/project-map/scripts/make_project_map.py` into your project's top folder and run it:

```
python3 make_project_map.py --log NOTES.md
```

It needs only Python 3.8+ and reads only file names, sizes and dates. It creates `PROJECT-MAP.md` with a hand-kept "Standing notes" half and a generated "Snapshot" half. Fill in the core notes once (how to run, how to test, what must not be touched) and add a line to your `CLAUDE.md` telling Claude to run the command first.

By default the command prints a brief map: the core notes, one index line for every note below the `**Watch out for**` line, and the newest log headings. `--find WORD [WORD]` prints the matching notes and log headings in full, `--line N` prints a line of the map in full, and `--full` prints everything. The file itself always keeps everything.

## Using smart-delegation

Nothing to set up. It applies when the session has a helper (subagent) tool; without one, its three habits (script before model, loops go to helpers, output goes to files) still reduce cost. The models it names are Anthropic's Haiku, Sonnet and Opus, plus the strongest model available to the session.

## License

MIT. See [LICENSE](LICENSE).
