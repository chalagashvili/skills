# skills

Agent skills you can install in one command.

## be-delusional

Give it any task, plan, or estimate. It pushes the target by 10x–100x, then
adds the checks that make the bigger target safe:

- names the small ceiling in your request (yours and the model's estimate)
- picks a rung on the 2x / 5x / 10x / 100x ladder and the lever to pull
- divides the estimate by 30 and sorts blockers into real, inherited, and
  verification constraints
- scans for brand-new tools and research past the model's training cutoff
- locks the goal to a hard invariant, a proof bar, and a kill rule
- rewrites your prompt and stops so you can review it

```text
/be-delusional Speed up our CI test suite. It takes about 12 minutes now.
/be-delusional We scoped SSO for enterprise customers at one quarter.
/be-delusional Pick which of our 3 onboarding designs to build next sprint.
```

## Install

**Any agent (Claude Code, Codex, Cursor, and others):**

```bash
npx skills add chalagashvili/skills --skill be-delusional
```

**Claude Code plugin:**

```text
/plugin marketplace add chalagashvili/skills
/plugin install be-delusional@chalagashvili-skills
```

**Manual (one file):**

```bash
mkdir -p ~/.claude/skills/be-delusional && curl -fsSL https://raw.githubusercontent.com/chalagashvili/skills/main/skills/be-delusional/SKILL.md -o ~/.claude/skills/be-delusional/SKILL.md
```

Or tell your agent: `Install the skill at https://github.com/chalagashvili/skills/tree/main/skills/be-delusional`

## Credits

- Based on [be-delusional](https://github.com/DannyMac180/skills/tree/main/be-delusional) by Dan McAteer (MIT).
- Idea from [Lauren Tan (@poteto)](https://x.com/poteto/status/2126754224843473374): "your prompts should feel a little delusional".
- Ladder, divide-by-30, constraint piles, kill rules, and `IMPOSSIBLE.md` from
  [Addy Osmani (@addyosmani)](https://x.com/addyosmani), "Your Ambition is your Agent's Bottleneck".

## License

MIT
