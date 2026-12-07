---
title: 'How to Install Skills in OpenCode'
description: 'A complete guide on how to add, list, update, and manage custom skills and extensions in OpenCode using the CLI or manual methods.'
pubDate: '2026-12-02'
heroImage: '/blog-placeholder-1.jpg'
categories: ['ai', 'tools', 'opencode', 'workflow']
language: en
---

# How to Install Skills in OpenCode

OpenCode allows you to extend your AI coding assistant with **skills**—modular packages of specialized instructions, workflows, and tool bindings that enable your agent to tackle specific domains, frameworks, and tasks effortlessly.

You can install, list, and manage skills instantly using the community `skills` CLI or manually. Here is how.

---

## 1. Installing Skills

### Method A: Using the `npx skills` CLI (Recommended)

To install a skill from any GitHub repository or registry:

```bash
npx skills@latest add owner/repo
```

#### Project vs. Global Scope
- **Project-Level (Default)**: Installs **inside the current project workspace** (`./opencode/skills/`). Shared with your team via Git.
- **Global-Level (`-g` / `--global`)**: Installs across **all projects** on your machine (`~/.config/opencode/skills/`):

```bash
npx skills@latest add owner/repo --skill my-specific-skill --agent opencode --global
```

### Method B: Manual Installation
1. Create your skills directory: `mkdir -p .opencode/skills`
2. Clone or copy your skill folder containing `SKILL.md` into `.opencode/skills/`.

---

## 2. Listing Installed Skills

To see all skills currently installed in your project or environment, run:

```bash
npx skills list
```
*(Or use the short alias `npx skills ls`)*

### Useful List Flags:
- **List global skills**: `npx skills ls --global` (or `-g`)
- **Filter by agent**: `npx skills ls --agent opencode`

---

## 3. Updating and Removing Skills

- **Update installed skills**:
  ```bash
  npx skills update
  ```
- **Remove a skill**:
  ```bash
  npx skills remove <skill-name>
  ```

---

## Best Practices

- **Keep skills focused**: Each skill should handle one cohesive domain (e.g., accessibility auditing or database queries).
- **Keep descriptions clear**: Ensure your `SKILL.md` description accurately reflects trigger phrases so the router invokes it at the right time.
- **Version control project skills**: Commit project-level skills to Git so your entire team benefits from the same AI agent capabilities.
