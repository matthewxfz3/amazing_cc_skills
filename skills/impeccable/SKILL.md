---
name: impeccable
description: Production-grade design system for AI-assisted frontend development. Comprehensive typography, color (OKLCH), layout, and motion guidance with anti-pattern detection to avoid generic AI aesthetics. Use when building web UIs that need distinctive, high-quality design — especially when the output must pass the "AI slop test". Includes craft mode (design-then-build), teach mode (project context setup), and a CLI detector for 24 common design quality issues.
author: pbakaus
source: https://github.com/pbakaus/impeccable
license: Apache-2.0
---

This skill guides the creation of production-grade, distinctive frontend interfaces that avoid generic AI aesthetics.

## Core Workflow

The skill operates in three modes:
1. **Context Gathering** (required first step) - Collects design context from instructions, `.impeccable.md`, or via "teach" mode
2. **Craft Mode** - Executes full design-then-build workflow
3. **Teach Mode** - One-time setup to establish project design context

## Design Execution Framework

**Typography**: Use modular type scales with distinct display and body fonts. Avoid overused defaults (Inter, Syne, DM Sans, Roboto). Apply the font selection procedure: identify brand voice in 3 words, reject reflex fonts, browse catalogs for contextual matches, cross-check against patterns.

**Color**: Employ OKLCH for perceptually uniform palettes. Tint neutrals toward brand hue. Apply the 60-30-10 rule (60% neutral, 30% secondary, 10% accent). Theme selection derives from audience and context, not defaults.

**Layout**: Use 4pt spacing scales with semantic tokens. Create visual rhythm through varied spacing and asymmetry. Implement responsive design via container queries for components, viewport queries for pages.

**Critical Bans** (instant tells of AI generation):
- Side-stripe borders on cards/alerts
- Gradient text using `background-clip`
- Glassmorphism as decoration
- Identical card grids repeated endlessly
- Centered layouts without intention

## Quality Standard

The "AI Slop Test": Would viewing this interface prompt "which AI made this?" If yes, redesign. The goal is making observers wonder "how was this created?" instead.

Implementation must match aesthetic ambition—maximalist designs require elaborate code; minimalist designs demand precision in spacing, typography, and restraint.
