# Claude Code copies

Claude Code only loads repo skills from `.claude/skills/<name>/SKILL.md`. These folders are copies of the matching folders in `skills/`, so the motion and polish set loads automatically.

`skills/` stays the source. When a skill there changes, re-copy it here:

```sh
cp -r skills/<name> .claude/skills/
```
