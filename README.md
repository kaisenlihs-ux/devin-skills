# devin-skills

A dedicated repository of [Agent Skills](https://docs.devin.ai/product-guides/skills) for Devin, kept in the recommended `.agents/skills/<name>/SKILL.md` layout so Devin indexes them across the organization (they appear under **Settings → Skills & Rules** once this repo is connected).

## Skills included

| Skill | Description | Upstream |
| --- | --- | --- |
| `ui-ux-pro-max` | UI/UX design intelligence: styles, color palettes, font pairings, UX guidelines, charts across many stacks. Includes a Python search engine (`scripts/search.py`) over CSV databases (`data/`). | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) |
| `design` | Brand identity, logos, corporate identity program, slides, banners, icons, social photos. | nextlevelbuilder/ui-ux-pro-max-skill |
| `design-system` | Token architecture, component specs, slide generation. | nextlevelbuilder/ui-ux-pro-max-skill |
| `brand` | Brand voice, visual identity, messaging frameworks, asset management. | nextlevelbuilder/ui-ux-pro-max-skill |
| `ui-styling` | shadcn/ui + Tailwind component styling and accessible UI patterns. | nextlevelbuilder/ui-ux-pro-max-skill |
| `slides` | Strategic HTML presentations with Chart.js and design tokens. | nextlevelbuilder/ui-ux-pro-max-skill |
| `banner-design` | Banners for social media, ads, website heroes, and print. | nextlevelbuilder/ui-ux-pro-max-skill |
| `canvas-design` | Create original visual art as `.png`/`.pdf` using a design-philosophy approach. Bundled fonts in `canvas-fonts/`. | [anthropics/skills](https://github.com/anthropics/skills) (`skills/canvas-design`) |

## Prerequisites

- Python 3.x (used by `ui-ux-pro-max` and several `design`/`design-system` scripts). No third-party Python packages required for the core search engine.

## Usage

Devin discovers these automatically once the repo is connected. You can also invoke one explicitly, e.g. `@skills:ui-ux-pro-max` or `@skills:canvas-design`.

Run the ui-ux-pro-max search engine directly:

```bash
python3 .agents/skills/ui-ux-pro-max/scripts/search.py "<query>" --domain <product|style|typography|color|landing|chart|ux> -n <n>
```

## Attribution & licenses

This repository vendors third-party skills, unmodified except for layout (symlinks dereferenced into real files, relocated under `.agents/skills/`):

- **ui-ux-pro-max** and its companion skills — MIT License, NextLevelBuilder. See `LICENSE-ui-ux-pro-max`.
- **canvas-design** — see `.agents/skills/canvas-design/LICENSE.txt` (Anthropic).

All credit to the original authors. Update with `uipro update` (CLI) or by re-vendoring from upstream.
