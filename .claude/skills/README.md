# Claude Code copies

Claude Code only loads repo skills from `.claude/skills/<name>/SKILL.md`. These folders are copies of the matching folders in `skills/`, so the motion and polish set loads automatically.

`skills/` stays the source. When a skill there changes, re-copy it here:

```sh
cp -r skills/<name> .claude/skills/
```

Two copies differ on purpose: `emil-design-eng` and `apple-design` have one extra sentence in their `description` so they don't compete with Impeccable on whole-page design. Keep that sentence when re-copying.
