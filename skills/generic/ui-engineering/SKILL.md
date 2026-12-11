---
name: ui-engineering
description: |
  Premium UI patterns with distinctive aesthetics. Anti "AI slop" design principles.
  Combines Tailwind v4, Shadcn UI, and Aceternity UI.
  Trigger: Activated when creating/styling components or working on UI patterns.
license: MIT
metadata:
  author: ai-library (merged with anthropics/skills frontend-design)
  version: "3.4"
  scope: [root, ui]
  auto_invoke:
    - "Creating/styling components"
    - "Working with Tailwind classes"
    - "Using Shadcn UI components"
    - "Adding animations (Aceternity)"
    - "Design system work"
    - "Building landing pages"
    - "Creating hero sections"
---

# UI Engineering - Distinctive Design

> **Core Principle:** Create distinctive, production-grade interfaces that feel intentional, not generic. Every design choice is deliberate, and none of the defaults listed below appears unless the brief asks for it.

---

## 🆕 What's New

> **Instruction for Claude:** When this skill is loaded, check this table and mention any entry relevant to what the developer is working on — before writing code.

| Version | Change | Affects |
|---------|--------|---------|
| Tailwind v4 | CSS-first config — `tailwind.config.js` replaced by `@import "tailwindcss"` + CSS variables in your stylesheet | All Tailwind projects upgrading from v3 |
| Tailwind v4 | `@theme` directive — define design tokens directly in CSS instead of JS config | Custom colors, spacing, fonts |
| Tailwind v4 | `@utility` directive — create custom utilities without a plugin | One-off utility classes |
| shadcn/ui (2025) | `npx shadcn@latest add` — components now use CSS variables from Tailwind v4 theme by default | Any new shadcn component installs |

---

## Anti "AI slop": distinctive design

Before writing UI code, establish a **bold aesthetic direction**.

### The AI slop checklist (avoid these)

| Anti-Pattern                    | Why It's Bad                     |
| ------------------------------- | -------------------------------- |
| Purple/blue gradients on white  | Overused, screams "AI generated" |
| Inter, Roboto, system fonts     | Generic, no personality          |
| Symmetric card grids            | Predictable, boring              |
| Generic hero with centered text | Seen a million times             |
| Rounded corners everywhere      | Safe but forgettable             |
| Stock-photo-style illustrations | Impersonal, corporate            |
| Cream/off-white page background | Default fallback, reads as template |
| Italic accent word in headlines | Default fallback, reads as template |
| "01 / 02 / 03" section labels   | Default fallback, reads as template |
| Monospace eyebrow labels        | Default fallback, reads as template |
| Pill-shaped buttons everywhere  | Default fallback, reads as template |

---

## 🚫 FORBIDDEN PATTERNS

- Generic "AI slop" aesthetics and the default safe theme — the checklist above.
- `@apply` in CSS — compose utilities in the component instead.
- Hardcoded colors like `bg-[#1a1a2e]` — use design tokens, so theming stays consistent.
- State changes without a transition.

Examples for each: `references/patterns.md`.

## ✅ REQUIRED PATTERNS

- Assemble `className` with `cn()`, so conflicting Tailwind classes merge instead of both applying.
- Composition over configuration: small components composed together, not one component with many props.
- React 19: named imports (`import { useState } from 'react'`), never `import React`.
- Values known only at runtime (a width from state) go in `style`; `className` holds static and conditional classes.

Examples, glassmorphism, micro-interactions and Tailwind v4 keyframes: `references/patterns.md`.

---

## References — read the one the task needs

| Task | Read |
|------|------|
| Building a page, landing section or new visual design | `references/design-direction.md` — direction contract, reference pool, response format, typography, color, layout |
| Choosing shadcn/ui vs Aceternity, or where a component lives | `references/components.md` |
| Writing component code, color/spacing systems, responsive layout, pre-commit checklist | `references/patterns.md` |
| Forms, mobile or touch interactions | `references/forms-and-touch.md` |
| Library docs and links | `references/ui-docs.md` |

---

_Skill Version: 3.4.0 | Merged with Anthropic frontend-design | Tailwind v4, Shadcn UI & Aceternity UI_
