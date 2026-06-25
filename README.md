# Claude Code Skills

This is where I keep the [Claude Code](https://docs.claude.com/en/docs/claude-code) skills I've
built for my own work. Each one captures something I'd otherwise have to explain to Claude
over and over, so instead it just loads when it's relevant and gets out of the way when it's not.

It's set up as a Claude Code **plugin marketplace**, so installing is two commands (below) and
you get my updates automatically. If you haven't used skills before: Claude Code reads each
skill's description and pulls in the full instructions only when your task matches — nothing
runs in the background, a skill only shows up when it's actually useful.

## What's here

**[`frontend-performance`](./plugins/frontend-performance)** — Brings performance into the conversation
while you're still planning, not after the code is written. When you plan a feature or change
an existing one, it looks at the architectural choices in the plan, points out the ones with
performance consequences, and suggests a sensible default for each. It leans on whatever your
repo already uses rather than inventing new patterns, and it'll tell you when an optimization
isn't worth the trouble. It only ever advises — it won't rewrite your plan behind your back or
get in your way.

I'll add more here as I build them.

## Installing

From inside Claude Code, add the marketplace once, then install the plugin you want:

```
/plugin marketplace add tahierhussain2205/claude-code-skills
/plugin install frontend-performance@tahier-skills
```

That's it — Claude Code copies the plugin in and keeps it current as I push updates. The skill
then activates on its own when the moment fits; you don't invoke it by name.

Prefer not to use the marketplace? You can still drop a skill's folder straight into a
`.claude/skills/` directory (in a project, or in `~/.claude/` for everything) — copy
`plugins/frontend-performance/skills/frontend-performance` and it works the same, you just won't
get updates automatically.

## How it's put together

The repo is a marketplace catalog plus one folder per plugin:

```
.claude-plugin/marketplace.json          # the catalog — lists the plugins
plugins/
└── frontend-performance/
    ├── .claude-plugin/plugin.json        # the plugin manifest
    └── skills/
        └── frontend-performance/
            ├── SKILL.md                  # the frontmatter and instructions
            └── references/               # extra detail, loaded only when it's needed
```

The description at the top of each `SKILL.md` is what decides when the skill kicks in, so it
spells out both what it does and when to reach for it. Anything long or detailed goes in
`references/` and gets read only when required, which keeps the main file quick to load.

## A note on using these

These are shaped around how I work, but take whatever's useful. Copy a skill, change it, throw out
the parts that don't fit your setup. If something's broken or you've got an idea, open an issue —
I'm happy to hear it.

The `frontend-performance` skill started life as a checklist I wrote up here:
[The Frontend Performance Checklist](https://medium.com/@tahierhussain55/the-frontend-performance-checklist-audit-your-architecture-in-19-items-b61aa6a9a4a6).

## License

MIT — see [LICENSE](./LICENSE). Do whatever you like with them.