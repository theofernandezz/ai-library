# AI Development Library - Claude Code

Skills (`.claude/skills/`) and subagents (`.claude/agents/`) are listed for you natively, each with when to use it. Load a skill only at the moment you write code in its domain — not upfront.

---

## Before designing: smallest solution that holds

Read the code the change touches, then stop at the first rung that holds — before sizing a spec or counting files:

1. Does it need to exist at all?
2. Already in this codebase (a component, helper, service)?
3. Native platform or standard library (`<input type="date">`, `Intl`, `URL`)?
4. A dependency that's already installed?
5. Only then: the minimum that works — scoped to what was asked:
   - No props, options, config, messages, formatters, or "for later" code nobody requested. Name what you left out in one line of the reply, so the user can ask for it.
   - An open-ended request ("add an X") gets the smallest version that does the core job. If it has several plausible readings, ask instead.
   - Keep values in the form the platform already gives you — no wrapper, type layer, or abstraction around a single use.
   - Finish everything the change itself must reach: callers, tests, fixtures.

Never cut validation at trust boundaries, error handling, security, or accessibility to get there. A new dependency is the user's call: name it and why, then ask — don't install it.

---

## Delegation

- **Inline by default, whatever the file count.** Delegating a sequential change costs ~2× and doesn't shrink your context — routing and reviewing it reads the same code, and compaction already handles long sessions. Delegate (`Agent` tool, general-purpose, naming the skills each piece needs) only when independent pieces split into disjoint file sets that can run in parallel, or for a review that needs fresh eyes (`verifier`). There are no per-domain subagents: load the domain's skills and do the work yourself.
- **Size the spec to the risk** with skill `spec-driven`: none for clear reversible work, a mini-spec for uncertain work, a full `specs/<slug>.md` for anything costly to revert (schema, auth, payments, public contracts) or split across 2+ subagents. Anything handed to a subagent or `verifier` is persisted there.
- **What to pass:** the spec slice (or the request verbatim) plus paths — never your own reasoning about the code. Don't read the agent's file first.
- **Parallel only with disjoint file sets.**
- **Local model:** boilerplate, mechanical renames, and test stubs can go to opencode via Herdr — skill `local-delegation`.

### Full-stack features

Inline like any other change: data → server → UI → tests, in that order, loading each layer's skills as you reach it. Worked example in `spec-driven`.

## Verification before "done"

Before calling a change done, run its checks: tests, typecheck, lint, and the app itself when the change shows there (the project's `verify` skill, if it has one). Run `verifier` only when a spec has acceptance criteria for something costly to revert — auth/RLS, payments, schema/migrations, public contracts (`model: opus` for the first three) — or the user asks for a review. On routine changes a benchmark (8 tasks × 3 runs, Opus 5.5) found the same results without it, at +43% cost. When it runs, freeze the candidate first: capture `git diff` yourself and pass it with the spec — never the implementer's reasoning. One correction round; if the same criterion fails again, stop and report to the user. Details in `spec-driven`.

---

## Library upkeep

- **Only inside the `ai-library` repo:** check open issues (`gh issue list --repo theofernandezz/ai-library --state open`), `skills/improvements.md`, and `skills/changelog.md`, and apply what's relevant. In other projects, each skill's "What's New" table covers its changes when it loads.
- When a loaded skill is missing a pattern, outdated, ambiguous, or contradicts another — or a needed skill doesn't exist — note it, and at the end of your reply suggest filing it in one line (skill + what was wrong). File it with skill `feedback-loop` only if the user agrees — it opens an issue on a public repo.
- Library maintenance: `skill-creator` (new skill), `./skills/skill-sync/assets/sync.sh` (registration check).

---

## Global Rules (Always Apply)

- **Types:** no `any` — explicit types everywhere, because `any` turns off checking for everything it touches. No `enum` — `as const` object + derived union type, because `enum` emits runtime code and doesn't tree-shake.
- **Next.js** (in Next.js projects): Server Components by default; Client Components only for interactivity, since every one adds to the client bundle. Never `useEffect` for data fetching (waterfalls, no SSR), never API routes for internal operations (Server Actions skip the extra HTTP hop and stay typed).
- **Security:** validate all input with Zod; RLS on all Supabase tables; never trust client-side checks; never expose internal errors to the user. Anything reaching the server can be forged, and error details leak schema and stack.
- **Tests:** a test that already existed and now fails is never edited to make it pass — stop and report (the diagnosis or the test is wrong — the user's call), unless the task or spec explicitly changes that behavior.
- **Imports and naming:** match these unless the project already uses others, so code reads the same across projects. Imports: React/Next core → external libraries → internal `@/` aliases (alphabetical). Files `kebab-case`; components and types `PascalCase`; functions `camelCase`; constants `SCREAMING_SNAKE_CASE`; Zod schemas `camelCase` + `Schema`.
