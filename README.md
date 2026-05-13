# myICOR Agent Skills

The official [`npx skills`](https://github.com/vercel-labs/skills) marketplace
for myICOR.

## Install

```sh
npx skills add myicor/skills
```

That command pulls every skill in this repo into your agent's skills directory
(`.claude/skills`, `.agents/skills`, etc. — wherever your agent looks). Tools
like Claude Code, Cursor, and other agentic editors auto-discover them.

Alternatively, via the official myICOR CLI:

```sh
npm install -g @myicor/cli
myicor skill add                 # defaults to myicor/skills
```

## Skills in this repo

| Skill | What it does |
|---|---|
| [`myicor-cli-quickstart`](./skills/myicor-cli-quickstart/SKILL.md) | Teaches AI agents how to authenticate the user with the myICOR CLI and call `auth login`, `auth whoami`, `mcp status`, and `skill add`. |

More coming. Inner-Circle-only skills live in the private companion repo
`myicor/skills-inner-circle` and are gated by GitHub access.

## Adding a skill

1. Create `skills/<your-skill-name>/SKILL.md`.
2. Required YAML frontmatter:
   ```yaml
   ---
   name: your-skill-name        # lowercase, hyphens allowed
   description: One-paragraph description of when the agent should use this skill.
   ---
   ```
3. Write the skill body in Markdown. Describe the tools the agent should
   invoke, when to invoke them, and what the outputs look like.
4. Open a PR. CI validates frontmatter.

## License

MIT — see [LICENSE](./LICENSE).
