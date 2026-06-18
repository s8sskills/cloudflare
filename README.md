# s8sskills / cloudflare

Serverless skills for **Cloudflare** — reusable, agent-ready instructions that
teach your AI coding agent how to build and deploy serverless apps on Cloudflare.

Part of [s8sskills](https://s8sskills.com): one skill pack per cloud vendor.

## Install

Install every skill in this pack into your agent (Claude Code, etc.):

```sh
npx skills add s8sskills/cloudflare
```

Or install a single skill:

```sh
npx skills add https://github.com/s8sskills/cloudflare/tree/main/skills/cloudflare-workers-deploy
```

`npx skills` is the open agent-skills installer ([vercel-labs/skills](https://github.com/vercel-labs/skills)).
It drops each skill into your agent's skills directory (e.g. `.claude/skills/`),
where the agent picks it up automatically when a task matches the skill's
`description`.

## Skills

| Skill | What it does |
| --- | --- |
| [`cloudflare-project-setup`](skills/cloudflare-project-setup/SKILL.md) | Install and authenticate Wrangler CLI, set up global/project configuration, and link local workspace directory to Cloudflare dashboard. |
| [`cloudflare-workers-deploy`](skills/cloudflare-workers-deploy/SKILL.md) | Deploy serverless code to Cloudflare Workers or static/SPA web assets to Cloudflare Pages using Wrangler CLI. |

## Layout

Skills follow the standard discovery layout — one directory per skill, each with
a `SKILL.md` whose YAML frontmatter declares `name` and `description`:

```
skills/
  cloudflare-project-setup/SKILL.md
  cloudflare-workers-deploy/SKILL.md
```

## Contributing

New Cloudflare serverless skill ideas welcome. Add a
`skills/<name>/SKILL.md` with `name` + `description` frontmatter and open a PR.
Keep each skill focused on one task, with concrete commands and a verification
step.

## License

See [LICENSE](LICENSE).
