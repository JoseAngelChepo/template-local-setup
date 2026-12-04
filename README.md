# template-local-setup

Claude **Agent Skill** for bootstrapping the template monorepo on **macOS**: clone [template-platform](https://github.com/JoseAngelChepo/template-platform) and [template-services](https://github.com/JoseAngelChepo/template-services), choose existing local MongoDB, MongoDB Atlas, or a requested local installation, configure env vars, and run both apps on localhost.

## Repositories

| Project | GitHub |
|---------|--------|
| Frontend (Next.js) | https://github.com/JoseAngelChepo/template-platform |
| Backend (NestJS) | https://github.com/JoseAngelChepo/template-services |

## Install the skill in Claude

This repo follows the [Agent Skills](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview) layout: `SKILL.md` at the root plus [`references/`](https://github.com/JoseAngelChepo/template-local-setup/tree/main/references).

### Setting up template-local-setup for Claude Code

**In your agent’s chat, send:**

```text
set up https://raw.githubusercontent.com/JoseAngelChepo/template-local-setup/main/SKILL.md
```

That URL is the raw `SKILL.md` on the `main` branch (same content as in this repo). Browse the project: [github.com/JoseAngelChepo/template-local-setup](https://github.com/JoseAngelChepo/template-local-setup).

### Claude.ai (custom skills)

1. Zip the repo contents (must include `SKILL.md` at the root of the zip).
2. **Settings → Capabilities → Skills → Upload skill**.
3. Invoke when you ask to set up the template, run localhost, or configure Mongo/env for the monorepo.

### Cursor

Copy or symlink this folder to `.cursor/skills/template-local-setup/` in your workspace, or add to user skills at `~/.cursor/skills/template-local-setup/`.

## What the skill does

- Step-by-step checklist from prerequisites through browser smoke-test
- Ask which MongoDB setup to use before installing anything; reuse local MongoDB or accept Atlas
- Prepare an ignored `.env` and notify the user when it is ready for their connection URL
- Optional local installation via Homebrew or Docker when requested
- Env var tables for both repos
- Optional Google OAuth and Resend
- Typecheck, lint, production build, and dependency-audit handoff checks
- Port conflict handling that preserves other projects and aligns frontend/API URLs
- Troubleshooting reference

## Structure

```text
template-local-setup/
├── SKILL.md                 # Main skill (required)
├── references/
│   ├── mongodb-mac.md
│   ├── mongodb-atlas.md
│   ├── environment.md
│   └── troubleshooting.md
└── README.md                # This file (humans only)
```

Per Anthropic authoring guidance: keep operational detail in `SKILL.md` under 500 lines; deep reference material lives in `references/`.

## License

MIT — see [LICENSE](LICENSE).
