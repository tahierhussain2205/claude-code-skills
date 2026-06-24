# Claude Code Skills

This is where I keep the [Claude Code](https://docs.claude.com/en/docs/claude-code) skills I've
built for my own work. Each one captures something I'd otherwise have to explain to Claude
over and over, so instead it just loads when it's relevant and gets out of the way when it's not.

If you haven't used skills before: a skill is just a folder with a `SKILL.md` inside. Claude
Code reads each skill's description and pulls in the full instructions when your task matches.
Nothing runs in the background — a skill only shows up when it's actually useful.

## What's here

**[`frontend-performance`](./.claude/skills/frontend-performance)** — Brings performance into the conversation
while you're still planning, not after the code is written. When you plan a feature or change
an existing one, it looks at the architectural choices in the plan, points out the ones with
performance consequences, and suggests a sensible default for each. It leans on whatever your
repo already uses rather than inventing new patterns, and it'll tell you when an optimization
isn't worth the trouble. It only ever advises — it won't rewrite your plan behind your back or
get in your way.

I'll add more here as I build them.

## Using a skill

Skills live in a `.claude/skills/` folder. From this repo's root, drop the one you want in there:

```bash
# Just for one project
cp -r .claude/skills/frontend-performance /path/to/your-project/.claude/skills/

# Or everywhere, for all your projects
cp -r .claude/skills/frontend-performance ~/.claude/skills/
```

Then carry on as normal — Claude Code picks it up on its own when the moment fits. If you think
you'll want my updates later, symlink the folder instead of copying it.

## How they're put together

Every skill is a self-contained folder:

```
.claude/skills/skill-name/
├── SKILL.md            # the frontmatter and instructions
└── references/         # extra detail, loaded only when it's needed
```

The description at the top of `SKILL.md` is what decides when a skill kicks in, so it spells out
both what the skill does and when to reach for it. Anything long or detailed goes in `references/`
and gets read only when required, which keeps the main file quick to load.

## A note on using these

These are shaped around how I work, but take whatever's useful. Copy a skill, change it, throw out
the parts that don't fit your setup. If something's broken or you've got an idea, open an issue —
I'm happy to hear it.

The `frontend-performance` skill started life as a checklist I wrote up here:
[The Frontend Performance Checklist](https://medium.com/@tahierhussain55/the-frontend-performance-checklist-audit-your-architecture-in-19-items-b61aa6a9a4a6).

## License

MIT — see [LICENSE](./LICENSE). Do whatever you like with them.