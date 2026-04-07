---
name: design-system-power-builder
displayName: DS Power Builder
description: Scaffold a complete design system skill project with operational governance, validation workflows, build system, and Kiro Power output. Generates a project pre-loaded with component specs, design heuristics, UI guidelines, copywriting standards, and technical references. Customize the content with your own design system data.
keywords:
  - design-system
  - skill-builder
  - scaffold
  - project-setup
  - shadcn
  - tailwind
  - kiro-power
  - agent-governance
  - workflows
  - components
  - accessibility
version: 1.1.0
author: AWS
---

# DS Power Builder

This power scaffolds a complete design system skill project. It generates a project with operational governance, validation workflows, a build system, and pre-loaded design system content — all configured for a single Kiro Power build target.

## Get started

To scaffold a new project, say:

> "Scaffold a new design system project"

The agent asks for a project name, then generates the full project structure with pre-loaded content, operational files, hooks, and an initial Kiro Power build. The generated project's README covers everything you need to know about working with it.

## What you can do

Once the scaffold completes, you have a working design system skill project. Here are the capabilities available to you, with example prompts.

### Scaffold a design system project

Set up a complete project with governance, workflows, and pre-loaded content.

> "Scaffold a new design system project"

### Look up component specs

Get the full spec for any of the 57 pre-loaded components — API, variants, accessibility, CSS variables, composition patterns.

> "Show me the button component spec"

### Check accessibility requirements

Review WCAG and WAI-ARIA requirements for any component or pattern.

> "What are the accessibility requirements for dialog?"

### Generate a theme

Create a new theme with light and dark values based on shadCN CSS variables.

> "Generate a dark theme for my project"

### Generate a Storybook config

Create Storybook setup and stories for your components.

> "Generate a Storybook setup for my components"

### Prototype a UI layout

Compose components into layouts using the design guidelines and UI composition rules.

> "Build a dashboard layout using sidebar and card components"

### Build the Kiro Power

Generate the distributable Kiro Power from your `/src` content. Trigger the `build-power` hook or say:

> "Build my power"

### Validate before committing

Run quality checks on your changes before committing. Trigger the `pre-commit-audit` hook.

### Sync component APIs

Check shadCN for component API updates and refresh your specs. Trigger the `manual-sync` hook or say:

> "Sync components"

## What gets generated

- Pre-loaded `/src` content: 57 component specs, 2 patterns, 4 templates, default theme, design guidelines, UI guidelines, copywriting standards, glossary, technical guides, Storybook config, Motion and Lucide references
- Operational files: agents.md, maintenance.md, build.md, workflows.md, optimization.md, error-recovery.md, index.md, mcp-setup.md
- Agent hooks: pre-commit-audit, build-power, manual-sync, optimization-audit
- Initial Kiro Power build in `/dist/kiro`
- README with full project documentation and capability reference

## Steering files

- `README.md` — Project README (copied to generated project root during scaffold)
- `scaffold-guide.md` — Agent instructions for scaffolding
- `ops-templates/` — Adapted operational files for the generated project
- `src-content/` — Pre-loaded scrubbed skill content
- `hook-templates/` — Agent hook files for the generated project

## License and support

This power is licensed under MIT.

- [Privacy Policy](https://aws.amazon.com/privacy/)
- [Support](https://github.com/DAE-UX/design-system-power-builder/issues)
