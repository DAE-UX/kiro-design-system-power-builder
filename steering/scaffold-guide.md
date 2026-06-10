# Scaffold Guide — Design System Power Builder

## Purpose

Agent instructions for scaffolding a new design system skill project. When the user activates this power and asks to scaffold a project, follow these steps.

## Trigger

User says "scaffold a new design system project", "set up a design system project", "create a design system skill", or similar.

## Steps

### 1. Ask for project name

Ask the user for a project name. This becomes the root directory name and the Kiro Power name. Must be lowercase, hyphen-separated, 1-64 characters.

### 2. Create project structure

Create the following directory structure in the current workspace:

```
{project-name}/
├── README.md
├── agents.md
├── mcp-setup.md
├── index.md
├── maintenance.md
├── build.md
├── error-recovery.md
├── optimization.md
├── workflows.md
├── changes.md
├── project-status.md
├── todos.md
├── .editorconfig
├── .kiro/hooks/
│   ├── pre-commit-audit.json
│   ├── pre-commit-audit.kiro.hook
│   ├── build-power.json
│   ├── build-power.kiro.hook
│   ├── manual-sync.json
│   ├── manual-sync.kiro.hook
│   ├── optimization-audit.json
│   └── optimization-audit.kiro.hook
├── /src
│   ├── /design-system
│   │   ├── design-system.md
│   │   ├── /components (57 files)
│   │   ├── /patterns (2 files)
│   │   └── /templates (4 files)
│   ├── /themes
│   │   └── default.md
│   ├── /guidelines
│   │   ├── /design (2 files)
│   │   └── /copywriting (2 files)
│   ├── /tech (5 files)
│   ├── /setup (1 file)
│   └── /workflows (1 file)
└── /dist/kiro/{project-name}/
    ├── POWER.md
    └── steering/...
```

### 3. Copy operational files

Copy all files from `ops-templates/` to the project root. Replace `{project-name}` placeholders in build.md and index.md.

### 4. Copy skill content

Copy all files from `src-content/` to the project's `/src` directory, maintaining the directory structure (components/, patterns/, templates/ as subdirectories of design-system/).

### 5. Copy hook templates

Copy all files from `hook-templates/` to the project's `.kiro/hooks/` directory. Both `.json` (v2) and `.kiro.hook` (v1) formats are provided for each hook. This ensures compatibility whether the consumer is on Kiro `0.12.315-insider`+ (which reads `.json`) or `0.12.138-stable` or earlier (which reads `.kiro.hook`). The `.kiro.hook` files can be removed once all contributors are on `0.12.315-insider` or later.

### 6. Generate default theme

Generate `src/themes/default.md` with full New York light and dark values. Source values from the official shadCN theming documentation (`https://ui.shadcn.com/docs/theming`). Include all standard shadCN contract variables — no custom groups.

### 7. Copy README and generate project files

- `README.md`: Copy from the power's root `README.md` to the project root. Replace `{project-name}` placeholders.
- `changes.md`: Format header + initial entry: `## {date} — Initial scaffold (Project initialization)`
- `project-status.md`: Fresh post-scaffold state
- `todos.md`: Empty with section headers
- `.editorconfig`: Standard config (trim trailing whitespace, final newline, 2-space indent for md)

### 8. Generate initial Kiro Power build

Run the build process against the pre-loaded `/src` content to generate the initial Kiro Power output in `dist/kiro/{project-name}/`.

### 9. Present the project to the user

After the scaffold completes, present the user with a summary of what was created, then follow up with the capability details so they know what to do next.

**First**, confirm the scaffold:
- State the project name and that the scaffold is complete
- Tell the user to start the "scaffold a design system project" workflow by customizing `/src` with their own design system content
- Point them to the README for full project documentation

**Then**, list what they can do now:
- Generate a theme — "Generate a dark theme for my project"
- Look up a component — "Show me the button component spec"
- Check accessibility — "What are the accessibility requirements for dialog?"
- Generate a Storybook config — "Generate a Storybook setup for my components"
- Prototype a layout — "Build a dashboard layout using sidebar and card components"
- Build the Kiro Power — trigger the `build-power` hook or say "build my power"
- Validate before committing — trigger the `pre-commit-audit` hook
- Sync component APIs — trigger the `manual-sync` hook or say "sync components"

---

## README

The README shipped with this power (`README.md` at the power root) is the project's primary orientation document. During scaffold, it is copied to the generated project root with `{project-name}` placeholders replaced. It covers what the project does, how to get started, capabilities with example prompts, project tools, technologies with swap guidance, and project structure.

Do not generate the README on the fly — copy the static file.
