---
title: 'How to Install Husky and Lint-Staged for Git Hooks'
description: 'Learn how to automatically run linters and formatters on staged git files before every commit using Husky and lint-staged, including fixing npm command not found issues.'
pubDate: '2026-12-07'
heroImage: '/blog-placeholder-1.jpg'
categories: ['git', 'tools', 'workflow', 'quality']
language: en
---

# How to Install Husky and Lint-Staged for Git Hooks

Ensuring code quality across a team is hard when linters are only run manually. **Husky** manages your Git hooks, and **lint-staged** runs your linters (like ESLint, Prettier, or TypeScript typechecks) exclusively on files you've staged for commit.

Here is the quick, modern setup guide.

---

## 1. Install Dependencies

Install both tools as development dependencies:

```bash
npm install --save-dev husky lint-staged
```

---

## 2. Initialize Husky

Run the Husky initialization command to set up the `.husky/` directory and configure the `prepare` script in your `package.json`:

```bash
npx husky init
```

This automatically adds:
- A `prepare` script in `package.json`:
  ```json
  "scripts": {
    "prepare": "husky"
  }
  ```
- A default `.husky/pre-commit` script file.

---

## 3. Configure `lint-staged`

Add a `lint-staged` configuration block in your `package.json` to map file glob patterns to your desired commands:

```json
{
  "lint-staged": {
    "*.{js,ts,jsx,tsx}": [
      "eslint --fix",
      "prettier --write"
    ],
    "*.{json,md,css}": [
      "prettier --write"
    ]
  }
}
```

---

## 4. Update the Pre-Commit Hook

Open `.husky/pre-commit` created in Step 2 and replace whatever is inside with:

```bash
npx lint-staged
```

---

## 5. Troubleshooting: "npm / npx command not found" in Husky

When committing via GUI clients (like VS Code, GitHub Desktop, or Sourcetree), Husky runs in a non-interactive shell where your node version manager (`nvm`, `fnm`, `volta`, etc.) or global `PATH` may not be loaded, resulting in:
```text
.husky/pre-commit: line 2: npx: command not found
husky - pre-commit script failed (code 127)
```

### Solution: Configure Husky Global Init Script

Husky automatically sources `~/.config/husky/init.sh` before running any git hook. You can initialize your node environment there so GUI apps and terminal commits both find `npm` and `npx`.

Create the config file:

**Using Bash / Git Bash / Linux / macOS:**
```bash
mkdir -p ~/.config/husky
touch ~/.config/husky/init.sh
```

**Using PowerShell (Windows):**
```powershell
if (!(Test-Path "$HOME\.config\husky")) {
    New-Item -ItemType Directory -Force -Path "$HOME\.config\husky"
}
Set-Content -Path "$HOME\.config\husky\init.sh" -Value 'eval "$(fnm env --shell bash)"'
```

Add your version manager startup code to `~/.config/husky/init.sh`:

**If using NVM (Node Version Manager):**
```shell
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
```

**If using FNM (Fast Node Manager) on Windows / macOS / Linux:**
```shell
eval "$(fnm env --shell bash)"
```

**Or if you want to load your full shell profile directly:**
```shell
. ~/.zshrc  # or ~/.bashrc
```

---

## 6. Test Your Setup

Stage some changes and make a commit:

```bash
git add .
git commit -m "chore: test husky and lint-staged"
```

Husky will intercept the commit, run `lint-staged` on your modified files, fix formatting/lint errors, and complete the commit successfully! If any lint error cannot be auto-fixed, the commit will be blocked until resolved.
