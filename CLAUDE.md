# CLAUDE.md

This file provides guidance for AI assistants working with the **awesome-claude-skills** repository.

## Project Overview

A curated, community-driven collection of practical Claude Skills maintained by ComposioHQ. Skills extend Claude's capabilities across Claude.ai, Claude Code, and the Claude API. The repository contains 30+ self-contained skill directories plus external skill references (95+ total).

- **License**: Apache 2.0 (individual skills may have proprietary licenses)
- **Owner**: ComposioHQ (tech@composio.dev)

## Repository Structure

```
awesome-claude-skills/
├── README.md                          # Main documentation with full skill catalog
├── CONTRIBUTING.md                    # Contribution guidelines and standards
├── CLAUDE.md                          # This file
├── .claude-plugin/
│   └── marketplace.json               # Central registry of indexed skills
├── <skill-name>/                      # 30+ skill directories at root level
│   ├── SKILL.md                       # Required: YAML frontmatter + instructions
│   ├── scripts/                       # Optional: executable helpers (Python/Bash)
│   ├── references/                    # Optional: reference docs loaded on-demand
│   └── assets/                        # Optional: templates, fonts, images
└── document-skills/                   # Multi-skill directory
    ├── docx/
    ├── pdf/
    ├── pptx/
    └── xlsx/
```

### Key Files

| File | Purpose |
|---|---|
| `README.md` | Full skill catalog, quickstart guide, categories, and contributing steps |
| `CONTRIBUTING.md` | Skill requirements, structure template, PR process, code of conduct |
| `.claude-plugin/marketplace.json` | JSON registry of ~27 indexed skills with metadata and categories |
| `template-skill/SKILL.md` | Minimal reference template for new skills |

## Skill Architecture

Each skill is a **self-contained, independent directory**. There are no shared dependencies, no monorepo tooling, and no cross-skill imports. Skills are designed to be cherry-picked individually.

### Skill Complexity Levels

- **Simple**: Single `SKILL.md` file (e.g., `template-skill`, `domain-name-brainstormer`)
- **Medium**: `SKILL.md` + `scripts/` + `assets/` (e.g., `artifacts-builder`)
- **Complex**: `SKILL.md` + `scripts/` + `references/` + `assets/` (e.g., `document-skills`, `mcp-builder`)

### SKILL.md Format

Every skill must have a `SKILL.md` with YAML frontmatter:

```yaml
---
name: skill-name          # kebab-case, lowercase
description: When Claude should use this skill.
license: [optional]        # If proprietary
---
```

Followed by markdown sections: purpose, when to use, instructions, examples, tips.

### Skill Categories

Skills are organized into these categories (used in both README.md and marketplace.json):

- **Document Processing** - Word, PDF, PowerPoint, Excel manipulation
- **Development & Code Tools** - Build tooling, testing, MCP servers, artifacts
- **Data & Analysis** - CSV analysis, research, database queries
- **Business & Marketing** - Branding, ads, lead generation, domain names
- **Communication & Writing** - Content writing, meeting analysis, social media
- **Creative & Media** - Image/video/GIF creation and enhancement
- **Productivity & Organization** - File management, invoices, resumes
- **Collaboration & Project Management** - Git workflows, wikis, code review
- **Security & Systems** - Forensics, metadata, threat hunting

## Development Conventions

### No Traditional Build System

- No package.json, tsconfig, or webpack at the repo level
- No CI/CD pipelines or automated testing
- No shared dependencies across skills
- Skills are markdown-based with optional bundled scripts

### Scripts

- Helper scripts are typically Python or Bash
- Scripts are designed as black-box utilities (called directly, not loaded into context)
- Scripts support `--help` flags for usage information
- Large scripts handle deterministic, repetitive tasks

### Adding New Skills

1. Create a new directory with a kebab-case name
2. Add a `SKILL.md` with proper YAML frontmatter
3. Add the skill to the correct category in `README.md` (alphabetical order)
4. Optionally register in `.claude-plugin/marketplace.json`
5. Follow the template in `CONTRIBUTING.md`

### README.md Conventions

- Skills listed alphabetically within their category
- Format: `- [Skill Name](./skill-name/) - One-sentence description.`
- External skills link to their GitHub repos
- Community contributions include author attribution: `*By [@username](url)*`
- No emojis in skill listings

### Commit and PR Conventions

- Branch naming: `add-skill-name`
- Commit messages: `Add [Skill Name] skill`
- PR title: `Add [Skill Name] skill`
- PRs must explain real-world use cases and include attribution

## Common Tasks

### Adding a new skill

1. Create `skill-name/SKILL.md` using the template from `CONTRIBUTING.md`
2. Add an entry to the appropriate category in `README.md` (alphabetical)
3. Optionally add an entry to `.claude-plugin/marketplace.json`
4. Test the skill across target platforms

### Updating marketplace.json

The registry at `.claude-plugin/marketplace.json` follows a strict schema. Each entry requires:
- `name`: kebab-case skill identifier
- `description`: one-sentence description
- `source`: relative path (e.g., `./skill-name`)
- `category`: one of `business-marketing`, `communication-writing`, `creative-media`, `development`, `productivity-organization`

### Editing existing skills

- Preserve the YAML frontmatter format in `SKILL.md`
- Keep instructions written for Claude, not end users
- Maintain progressive disclosure: core instructions in `SKILL.md`, detailed docs in `references/`
- Ensure safety checks before destructive operations

## Important Notes

- Skills must solve real problems based on actual use cases, not hypothetical scenarios
- Skills should be portable across Claude.ai, Claude Code, and API
- Always attribute inspiration sources
- Individual skills may have different licenses from the repo (check `LICENSE.txt` in skill directories)
- The `connect-apps-plugin/` directory provides Composio integration for 500+ app connections
