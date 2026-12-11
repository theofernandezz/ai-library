# Components

Read when choosing between shadcn/ui and Aceternity, or deciding where a component lives. Part of the `ui-engineering` skill.

## 🧩 Component Libraries: Shadcn UI vs Aceternity UI

Use **both libraries** strategically based on their strengths:

### Shadcn UI — Core Primitives & Forms

Use Shadcn for **functional, accessible components** that need to be reliable and composable.

| Component Type         | Examples                                                 |
| ---------------------- | -------------------------------------------------------- |
| **Form Controls**      | Input, Textarea, Select, Checkbox, Radio, Switch, Slider |
| **Dialogs & Overlays** | Dialog, Sheet, Popover, Tooltip, Dropdown Menu           |
| **Data Display**       | Table, Accordion, Tabs, Separator                        |
| **Feedback**           | Alert, Toast, Progress, Skeleton                         |
| **Navigation**         | Navigation Menu, Breadcrumb, Pagination                  |
| **Buttons & Actions**  | Button, Toggle, Toggle Group                             |

```tsx
// ✅ Use Shadcn for forms and core UI
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Dialog, DialogContent, DialogTrigger } from "@/components/ui/dialog";
import { Select, SelectContent, SelectItem } from "@/components/ui/select";
```

### Aceternity UI — Animations & Visual Impact

Use Aceternity for **eye-catching, animated components** that create visual wow-factor.

| Component Type           | Examples                                          |
| ------------------------ | ------------------------------------------------- |
| **Hero Sections**        | Spotlight, Lamp, Vortex, Aurora Background        |
| **Backgrounds**          | Dot Background, Grid Background, Beams, Particles |
| **Cards & Containers**   | 3D Card, Hover Effect Cards, Glowing Cards        |
| **Text Effects**         | Text Generate, Typewriter, Text Reveal, Wavy Text |
| **Scroll Effects**       | Scroll Reveal, Parallax Scroll, Sticky Scroll     |
| **Interactive Elements** | Floating Dock, Moving Border, Sparkles            |
| **Navigation**           | Floating Navbar, Sidebar with animation           |

```tsx
// ✅ Use Aceternity for visual impact
import { SpotlightCard } from "@/components/aceternity/spotlight-card";
import { BackgroundBeams } from "@/components/aceternity/background-beams";
import { TextGenerateEffect } from "@/components/aceternity/text-generate-effect";
import { FloatingDock } from "@/components/aceternity/floating-dock";
```

### Decision Matrix

| Need                        | Use            | Reason                                 |
| --------------------------- | -------------- | -------------------------------------- |
| Form with validation        | **Shadcn**     | Accessible, works with react-hook-form |
| Hero section for landing    | **Aceternity** | Visual impact, animations              |
| Modal/Dialog                | **Shadcn**     | Proper focus management, a11y          |
| Animated card hover effects | **Aceternity** | 3D transforms, glow effects            |
| Data table                  | **Shadcn**     | Sorting, filtering, pagination         |
| Background effects          | **Aceternity** | Beams, particles, grids                |
| Dropdown menu               | **Shadcn**     | Keyboard navigation, ARIA              |
| Text animations             | **Aceternity** | Typewriter, reveal effects             |
| Toast notifications         | **Shadcn**     | Consistent, accessible                 |
| Floating navigation         | **Aceternity** | Dock effect, animations                |

### File Organization

```
components/
├── ui/                    # Shadcn primitives
│   ├── button.tsx
│   ├── input.tsx
│   ├── dialog.tsx
│   └── ...
├── aceternity/            # Aceternity components
│   ├── spotlight-card.tsx
│   ├── background-beams.tsx
│   ├── text-generate-effect.tsx
│   └── ...
├── patterns/              # Composed patterns (mix both)
│   ├── hero-section.tsx   # Aceternity background + Shadcn CTAs
│   └── feature-card.tsx   # Aceternity effects + Shadcn content
├── shared/                # Used by 2+ features
└── [feature]/
    └── ...
```

> **With Atomic Design** (`atoms/molecules/organisms/templates`): `ui/` and `aceternity/` are vendored third-party primitives, not a tier of your design system. Pages don't import `ui/` as if it were `atoms/` — wrap or re-export what is reused through `atoms/`, or compose it directly inside a colocated component that is itself the composition point (e.g. a route's dialog). Never let `ui/` become a second, competing component hierarchy.

---

---

## 🧱 Component Architecture

```
components/
├── ui/                    # Shadcn primitives (forms, dialogs, data)
│   ├── button.tsx
│   ├── input.tsx
│   ├── card.tsx
│   └── dialog.tsx
├── aceternity/            # Aceternity effects (animations, backgrounds)
│   ├── spotlight-card.tsx
│   ├── background-beams.tsx
│   └── floating-dock.tsx
├── patterns/              # Composed patterns (mix both libraries)
│   ├── form-field.tsx
│   ├── page-header.tsx
│   └── empty-state.tsx
└── [feature]/             # Feature-specific
    ├── project-card.tsx
    └── task-list.tsx
```

### Pattern Component Example

```typescript
// components/patterns/page-header.tsx
interface PageHeaderProps {
  title: string
  description?: string
  action?: React.ReactNode
}

export function PageHeader({ title, description, action }: PageHeaderProps) {
  return (
    <div className="flex items-start justify-between">
      <div className="space-y-1">
        <h1 className="text-2xl font-semibold tracking-tight">{title}</h1>
        {description && (
          <p className="text-muted-foreground">{description}</p>
        )}
      </div>
      {action && <div>{action}</div>}
    </div>
  )
}

// Usage
<PageHeader
  title="Projects"
  description="Manage your active projects"
  action={<Button><Plus className="size-4 mr-2" /> New Project</Button>}
/>
```

---
