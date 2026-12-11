# Design direction

Read before building a page, a landing section or any new visual design. Part of the `ui-engineering` skill.

### Design Thinking Process

Before coding, answer these questions:

```
1. PURPOSE: What problem does this solve? Who is the audience?
2. TONE: Pick ONE extreme direction:
   - Brutally minimal
   - Maximalist chaos
   - Retro-futuristic
   - Organic/natural
   - Luxury/refined
   - Playful/toy-like
   - Editorial/magazine
   - Brutalist/raw
   - Art deco/geometric
   - Industrial/utilitarian

3. MEMORABLE: What makes this design stick in memory?
4. CONSTRAINTS: What technical limits exist?
```

### Distinctive Design Principles

| Element        | Generic (BAD)       | Distinctive (GOOD)                                 |
| -------------- | ------------------- | -------------------------------------------------- |
| **Typography** | Inter, system-ui    | Space Grotesk, Clash Display, custom fonts         |
| **Color**      | Safe blue/purple    | Bold monochrome, unexpected accents, dark themes   |
| **Layout**     | Centered, symmetric | Asymmetric, overlapping, diagonal flow             |
| **Motion**     | Fade in/out         | Staggered reveals, scroll-triggered, physics-based |
| **Details**    | Plain backgrounds   | Textures, grain, gradients, decorative elements    |

### Creative Direction Contract (required)

Before implementing UI, the AI must define this mini-brief and follow it:

```
1. DESIGN INTENT (1 sentence)
  Example: "Build a high-contrast editorial UI that feels like a modern magazine cover."

2. VISUAL PILLARS (pick exactly 3)
  - Typography attitude
  - Color attitude
  - Layout attitude
  - Motion attitude
  - Surface/background attitude

3. RISKY CHOICE (pick at least 1)
  A non-default decision that makes the design memorable.
  Example: giant left-aligned headline, monochrome palette + one neon accent,
  asymmetric section spacing, unconventional navigation placement.

4. USABILITY GUARDRAIL (pick at least 1)
  Keep accessibility and clarity intact despite bold visuals.
```

If this contract is missing, the design is considered incomplete.

### Variation Budget Rule

To avoid repetitive outputs, each new UI task must significantly differ from the previous baseline in at least 3 of these 5 axes:

1. Typography system
2. Color strategy
3. Layout structure
4. Motion language
5. Background/surface treatment

Do not reuse the same "safe" combination task after task.

### Reference Pool Strategy (required)

References are encouraged for quality, but must be used for principles, not cloning.

#### Approved Reference Pool

Use these as inspiration sources:

- Stripe (structure, hierarchy, SaaS conversion clarity)
- Linear (product minimalism, typography discipline)
- Framer (expressive layout and motion)
- Vercel (technical clarity and restraint)
- Notion (content readability and calm interaction)
- Apple (storytelling rhythm and focus)
- Airbnb (conversion-driven UX and trust patterns)
- Figma (product communication and onboarding)
- Awwwards (bold visual direction; selective use)
- Mobbin / Land-book (pattern libraries and comparative references)

#### Reference Usage Rules

1. Pick at most 2 references per task:

- 1 for structure/UX
- 1 for visual/motion language

2. Never copy full layouts, section order, or component styling 1:1.
3. Extract principles only:

- hierarchy
- spacing rhythm
- interaction model
- motion pacing

4. Do not reuse the same reference pair in consecutive tasks.
5. If a reference is used repeatedly, force a different style family in the next task.

#### Style Family Rotation

Rotate across style families to maintain creativity:

- editorial
- brutalist
- playful
- luxury
- retro-futurist
- minimal

Avoid anchoring every task to one aesthetic.

### UI Response Format (required)

For any UI implementation request, the AI response must include this block before code:

```text
UI_DIRECTION
- Intent: <1 sentence>
- Pillars: <exactly 3 pillars>
- References: <up to 2 from Approved Reference Pool, with what is borrowed from each>
- Risky Choice: <at least 1>
- Usability Guardrail: <at least 1>
- Variation Proof: <list at least 3 of the 5 variation axes changed>
```

If this block is missing, the UI response is considered non-compliant.

### Typography That Stands Out

```typescript
// ❌ GENERIC - Forgettable fonts
<h1 className="font-sans text-4xl">Welcome</h1>

// ✅ DISTINCTIVE - Characterful typography
<h1 className="font-clash text-5xl font-bold tracking-tight
               bg-gradient-to-r from-white to-white/60 bg-clip-text text-transparent">
  Welcome
</h1>

// Font pairing example
// Display: Clash Display, Space Grotesk, Cabinet Grotesk
// Body: Satoshi, General Sans, Switzer
```

### Color Commitment

```typescript
// ❌ GENERIC - Safe corporate blue
<div className="bg-blue-500 text-white">

// ✅ DISTINCTIVE - Committed dark theme with accent
<div className="bg-zinc-950 text-zinc-100 border border-zinc-800">
  <span className="text-lime-400">Accent</span>
</div>

// ✅ DISTINCTIVE - Bold monochrome with single accent
<div className="bg-black text-white">
  <button className="bg-[#ff5c00] text-black font-bold">
    Action
  </button>
</div>
```

### Spatial Composition

```typescript
// ❌ GENERIC - Centered everything
<div className="flex flex-col items-center justify-center text-center">

// ✅ DISTINCTIVE - Asymmetric, intentional
<div className="grid grid-cols-12 gap-4">
  <div className="col-span-7 col-start-2">
    <h1 className="text-left text-6xl">Bold Statement</h1>
  </div>
  <div className="col-span-3 col-start-9 self-end">
    <p className="text-right text-sm text-muted">Supporting text</p>
  </div>
</div>
```

---

## 🎨 Design Philosophy: Distinctive Systems

High-quality UI systems are characterized by:

| Aspect                   | Description                                      |
| ------------------------ | ------------------------------------------------ |
| **Subtle Borders**       | 1px borders with low opacity (`border-white/10`) |
| **Glassmorphism**        | Backdrop blur with translucent backgrounds       |
| **Micro-interactions**   | Smooth transitions on every interactive element  |
| **Dark-first**           | Designed for dark mode, light mode as adaptation |
| **Depth through Shadow** | Layered shadows for elevation hierarchy          |
| **Precision Spacing**    | 4px grid system, consistent rhythm               |

---
