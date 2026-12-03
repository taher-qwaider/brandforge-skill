# BrandForge — AI Logo & Brand Identity Designer Skill

An open [Agent Skill](https://agentskills.io) that turns your AI agent into a collaborative brand strategist and logo designer. Instead of generating random logos from a company name, BrandForge walks the client through a staged process:

1. Brand Discovery
2. Brand Nouns
3. Ideation
4. Black & White Concepts
5. Identity Development
6. Refinement
7. Delivery

It keeps project memory, a decision history, and controlled iteration so approved directions are never lost. Everything is plain Markdown and JSON, so it works with any agent that can read files.

## Installation

> Replace `YOUR-USERNAME` with the GitHub account that hosts this repo.

### Any skill-compatible agent (quickest)

```bash
npx skills add YOUR-USERNAME/brandforge-skill
```

### Claude Code

```bash
git clone https://github.com/YOUR-USERNAME/brandforge-skill.git
# For all your projects:
cp -r brandforge-skill/brandforge ~/.claude/skills/
# Or for one project only:
cp -r brandforge-skill/brandforge .claude/skills/
```

### Claude.ai / Claude Desktop

1. Download this repo (**Code → Download ZIP**) and unzip it.
2. Zip just the `brandforge/` folder.
3. Go to **Settings → Capabilities → Skills → Upload skill** and pick that zip.

### OpenAI Codex, Cursor, GitHub Copilot, Gemini CLI and other agents

Copy the `brandforge/` folder into your agent's skills directory (see your agent's documentation for the location).

### Agents without skill support (ChatGPT, custom agents, etc.)

Upload the `brandforge/` folder (or paste `brandforge/SKILL.md` as instructions) and make sure the agent can read the supporting files in `core/`, `workflows/` and `templates/`.

## Usage

After installing, say:

> **Start a new BrandForge project.**

For best results, connect an image-generation tool, and a vector editor or SVG-generation capability for production-ready files. See [`brandforge/README.md`](brandforge/README.md) for details.

## Repository layout

```
brandforge/
├── SKILL.md      # entry point
├── core/         # memory, phase management, decision history, interaction rules
├── workflows/    # the seven design phases
├── templates/    # project state, brand brief, evaluations, guidelines
└── examples/     # sample project and iteration history
```

## License

[MIT](LICENSE)
