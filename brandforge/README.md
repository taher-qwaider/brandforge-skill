# BrandForge

**A platform-independent, human-centered AI logo and brand identity design skill.**

BrandForge guides a client through a structured design process instead of generating random logos from a company name. It combines brand discovery, visual research, ideation, concept selection, identity development, controlled refinement, and final delivery.

## Package contents

- `SKILL.md` — main agent instructions and orchestration rules.
- `core/` — persistent memory, phase management, decision history, interaction, and visual interface rules.
- `workflows/` — detailed instructions for the seven design phases.
- `templates/` — portable project state, brand brief, concept evaluation, decision log, and guidelines templates.
- `examples/` — sample project and iteration history.

## How to use

1. Give the AI agent the complete `brandforge/` folder or install it using the host platform's skill mechanism.
2. Make `SKILL.md` the entry point.
3. Ensure the agent can read the supporting Markdown and JSON files.
4. Connect image generation when available. For production-ready vectors, also connect a vector editor or SVG-generation capability.
5. Keep the project state file with the project, or use equivalent persistent storage.
6. Start with: **"Start a new BrandForge project."**

## Platform compatibility

The core methodology uses Markdown and JSON and is platform-independent. HTML is specified as an optional interface layer. A host agent may implement that layer using HTML/CSS/JavaScript, native UI components, or another supported interactive interface.

The package does not itself contain an image-generation engine, a hosting service, or an executable web application. Those capabilities must be supplied by the host AI platform or connected tools.

## Important design principle

Do not confuse an attractive generated picture with a finished logo. Validate spelling, geometry, scalability, contrast, vector editability, and export quality before final delivery. Never claim legal uniqueness or trademark clearance without appropriate research.
