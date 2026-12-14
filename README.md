# mc-client-dev

Cursor Agent Skill for Minecraft client-side modding and custom client development. It covers Fabric, Mixins, rendering, ClickGUI, HUD modules, event buses, client networking, and performance on modern Minecraft versions.

The skill auto-activates when the conversation is about Minecraft client code. `SKILL.md` is the skill. This file is the install guide.

## Install from GitHub

Replace `<owner>` with the GitHub user or organization that publishes this repository. The clone destination must be the skill folder itself, so `SKILL.md` lands at the path below.

### Personal skill (all projects)

macOS or Linux:

```bash
mkdir -p ~/.cursor/skills
git clone https://github.com/<owner>/mc-client-dev.git ~/.cursor/skills/mc-client-dev
```

Windows PowerShell:

```powershell
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.cursor\skills" | Out-Null
git clone https://github.com/<owner>/mc-client-dev.git "$env:USERPROFILE\.cursor\skills\mc-client-dev"
```

If the GitHub repository contains this folder as a subdirectory instead of at the repo root, clone it anywhere and copy `mc-client-dev` to that same skills path.

### Project skill (this mod repo only)

From the mod repository root:

```bash
mkdir -p .cursor/skills
git clone https://github.com/<owner>/mc-client-dev.git .cursor/skills/mc-client-dev
```

Commit `.cursor/skills/mc-client-dev` if teammates should get the skill with the project. Use a submodule or a copied snapshot if you do not want a nested clone.

### After installing

Start a new Cursor agent chat. Cursor reads skills from:

| Scope | Path |
| --- | --- |
| Personal | `~/.cursor/skills/mc-client-dev/SKILL.md` |
| Project | `.cursor/skills/mc-client-dev/SKILL.md` |

On Windows, `~` is `%USERPROFILE%`.

### Update

Personal install:

```bash
git -C ~/.cursor/skills/mc-client-dev pull
```

Project install:

```bash
git -C .cursor/skills/mc-client-dev pull
```

## Publish this folder

The repository root should be this directory, with `SKILL.md` beside `README.md`:

```
mc-client-dev/
├── SKILL.md
└── README.md
```

```bash
cd mc-client-dev
git init
git add SKILL.md README.md
git commit -m "Add Minecraft client development skill"
git remote add origin https://github.com/<owner>/mc-client-dev.git
git push -u origin main
```

## What the agent will do

- Match the project's Minecraft version, Fabric loader, and Yarn or Mojang mappings.
- Write complete Java and Mixin source files, plus the `mixins.json` or module registration step for each new class.
- Build client features in the existing architecture: modules, event buses, HUD and world rendering, ClickGUI, packet handling, movement, and hot-path performance.
