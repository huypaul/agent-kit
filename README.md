# agent-kit

> Curated AI agent skills and specialized agents for disciplined, minimal-diff engineering.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## Quick Install

Install all skills or pick specific ones via `skills.sh`:

```bash
npx skills add huypaul/agent-kit
```

## Available Skills

| Skill                                                  | Category             | Description                                                                                    |
| ------------------------------------------------------ | -------------------- | ---------------------------------------------------------------------------------------------- |
| [`surgical-coding`](./skills/surgical-coding/SKILL.md) | Engineering Workflow | Disciplined, low-noise workflow for minimal diffs, context verification, and objective checks. |

## Available Agents

_Coming soon - specialized agents combining multiple skills for focused engineering workflows._

## Repository Structure

```text
agent-kit/
├── skills/                     # Standalone reusable skills
│   └── surgical-coding/
│       └── SKILL.md
├── agents/                     # Role-based AI agents
├── README.md
└── LICENSE

```

## Manual Usage (IDE Rules)

If you prefer manual setup instead of the CLI, copy the contents of any `SKILL.md` (excluding the YAML frontmatter if not supported by your tool) into your IDE's rules file:

- **Cursor:** `.cursor/rules/<skill-name>.mdc`
- **Windsurf:** `.windsurfrules`
- **GitHub Copilot:** `.github/copilot-instructions.md`

## Contributing

Issues, feedback, and pull requests are welcome. If you spot an edge case or want to propose a new skill or agent, feel free to open an issue.

## License

Distributed under the [MIT License](https://www.google.com/search?q=LICENSE).

```

```
