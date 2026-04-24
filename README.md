# Wiom Design System — Claude Code Skill

The single source of truth for all Wiom org tools. Desktop-first, light mode only.

- 64 color tokens (bg / text / stroke / icon / CTA / overlay)
- 16 typography tokens · 14 spacing · 7 radius · 2 stroke · 5 shadow
- 12-column grid, 3 container variants, 3 layout patterns
- Material Icons Filled · Noto Sans
- Nielsen's 10 heuristics · WCAG AA

## Install

Run this in your terminal — it clones the skill into your Claude Code skills directory:

```bash
git clone https://github.com/4e1-coder/wiom-design-system.git ~/.claude/skills/wiom-design-system
```

Windows PowerShell:

```powershell
git clone https://github.com/4e1-coder/wiom-design-system.git "$env:USERPROFILE\.claude\skills\wiom-design-system"
```

## Use

Restart Claude Code. The skill activates automatically whenever you build, review, or edit UI for Wiom — trigger words include colors, fonts, spacing, padding, margin, icons, breakpoints, responsive, accessibility, border-radius, box-shadow, border, layout, grid, heuristics, UX review, design system, wiom ui.

You can also invoke it explicitly: `/wiom-design-system`.

## Update

```bash
cd ~/.claude/skills/wiom-design-system && git pull
```

## Uninstall

```bash
rm -rf ~/.claude/skills/wiom-design-system
```
