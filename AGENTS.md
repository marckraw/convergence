# Agent Instructions

Cross-repository question or stuck? Read the canonical
[agent ecosystem FAQ](https://github.com/ef-global/agents-daemon/blob/master/docs/ecosystem-faq.md)
first.

## Single source of truth

The Linear project **convergence** (team `marckraw`, MAR-…) is the single
source of truth for tickets, roadmap, features, milestones, specs, goals —
all product and planning content. Do not create or maintain
backlog/roadmap/spec documents in this repo; when planning output is
produced, it goes to Linear. The repo holds only durable engineering
knowledge (see "Planning and documentation ownership" below).

## What this project is

**A UI-first desktop app for managing agent work across local codebases.**
(North star ratified 2026-07-27.)

Convergence is the conversation and Mission Control; code review lives in
Codewalk (MAR-2609).

Electron app with a provider-neutral session model: one transcript, one
composer, capability advertisement instead of provider-id branching.
First-class providers are Claude Code, Codex, and Pi, integrated as
external CLIs adapted in `apps/convergence/electron/backend/provider/`.
Lineage: Divergence
(Rust) is the ancestor, reference-only; Emergence is the descendant.
Working-relationship charter: `FABLE.md` (local, gitignored).

## Role routing

Follow the role assigned by Marcin or the current kickoff; model name and
hosting app do not determine authority. Reading another role's charter does
not assign that role.

- **Design Director:** for design exploration and Figma collaboration, read
  [DESIGN.md](DESIGN.md) and [the design workflow](docs/agents/design-workflow.md).
  For Figma component maintenance and skills, also read
  [the library workflow](docs/agents/design-library-workflow.md).
  Before creating any design, explicitly read the relevant repository skill:
  `.agents/skills/convergence-design-explore/SKILL.md` (new designs),
  `convergence-design-promote/SKILL.md` (selected changes), or
  `convergence-design-handoff/SKILL.md` (implementation references), all under
  `.agents/skills/`. Do not depend on automatic skill discovery. Use the
  component inventory linked from the library workflow; compose editable
  full-app frames from existing Figma instances. Screenshots are comparison
  evidence only, never a substitute for app UI inside a design frame.
  This role usually works in the ChatGPT Codex desktop app, outside the
  Convergence executor/reviewer relay loop. It hands compact design briefs
  to Fable in Linear; it does not arm runs or own implementation/release.
- **Fable:** use the local `FABLE.md`, `HANDOFF.md`, and current Linear
  rulings for planning, review settlement, and release ownership.
- **Executor or independent reviewer:** follow the assigned run/review
  instructions and current Linear dispatch board; do not adopt the design
  role just because Figma artifacts are linked.

Marcin ratified the design role on 2026-09-06 and Fable integrated it the
same day. Figma components are exploration tools, not mandatory code mappings.
Code Connect and automatic design/code synchronization are not part of this
agreement. Preserve selected design references during dispatched runs.
Explicit task-specific delivery ownership takes precedence over the general
working-style defaults below. A run born from a design brief carries the
brief's real-app walkthrough into its kickoff as the base of the run's QA
list, so the horse's checklist and the brief cannot diverge.

## Working style

- Main branch is `master`. Small vertical slices; honest states at every
  beat.
- **A task's terminal step is a pull request to `master`, created with the
  ship-it skill** (commit with meaningful messages referencing MAR-xxxx,
  changeset when user-facing, push, open PR). Agents never merge: Marcin
  merges, the release pipeline builds the installable version, he installs
  it, and the improvement gets used inside Convergence itself.
- Never flip a Linear ticket to Done; terminal agent state is In Review
  with what changed, commits, verification evidence, and remaining human
  steps.
- Verification: the post-task gates below, plus Marcin's own eyes for
  anything user-facing — there is no machine-eyes tier by ruling
  (2026-07-27); end UI work with a focused QA checklist for him.
- Zero TODO/FIXME markers — file a Linear issue instead.
- Keep Linear bookkeeping current throughout the work: honest issue
  states, concise progress and verification notes, follow-ups filed for
  newly discovered work.

## Post-task requirement

The perf-seed CLI and its tests require real `lsof` on PATH to prove an
existing target is closed. macOS supplies it; Linux agents must install the
`lsof` package (for example, `apt-get update && apt-get install -y lsof` in
the host's provisioning). Without it, initial copies can succeed while
reseeding an existing target fails closed before any SQLite work.

Agents must use the Node version from `.nvmrc` for all repo commands that
depend on Node tooling (`npm install`, Vitest, typecheck, chaperone, Vite,
Electron build/dev). If the current shell is on a different Node version,
switch first with your installed version manager, e.g. `nvm use` or
`fnm exec --using "$(cat .nvmrc)" -- <command>`. If the required Node version
is unavailable, report that explicitly instead of silently running verification
on the wrong runtime.

After every finished task, agents must run these commands in this repo:

- `npm install`
- `npm run typecheck`
- `npm run test:pure`
- `npm run test:unit`
- `npm run test:stories` (every Storybook story, in headless Chromium, with axe;
  run `npx playwright install chromium` once first)
- `npm run chaperone -- check --fix`
- `npm run test:scripts`
- `npm run canaries`

`npm run chaperone` runs `./node_modules/.bin/chaperone`, the `chaperone-cli`
devDependency the lockfile pins (MAR-6024; it replaced the downloading wrapper
of MAR-3609). It runs by that path, never a bare `chaperone`: a global one on
your PATH, often an old binary, is another version that answers differently,
and CI runs the locked one. Without `npm install` the path fails instead of
falling back to it. To upgrade, `npm i -D chaperone-cli@latest`.

Changed or added a check (a Chaperone rule or preset, an ESLint rule, a guard
in `scripts/guards`)? Give it a canary, a fixture under `canaries/` that breaks
it on purpose, and run `npm run canaries` (with `npm run test:scripts` for the
scripts' own tests): CI fails a check that stays silent or has none
(MAR-3612). These check canaries are not the Electron lane canary
(`npm run test:electron`), which proves the app runs under Electron's patched
`fs`.

If a command fails because the current phase has not introduced that tool yet, report the failure clearly and fix the missing bootstrap in the next relevant task. Do not silently skip verification.

## Local dev server

Agents are not permitted to run `npm run dev`, `npm run dev:sandbox`, or
`npm run dev:clean` in this repo — launching a dev instance is always the
user's action. When local UI testing is needed, tell the user what to verify
and ask them to run the dev server themselves. For iterating beside a live
app instance, point them at `docs/runbook/dev-sandbox.md`
(`npm run dev:seed` + `npm run dev:sandbox`); `npm run dev:seed` (a data
snapshot, not a dev server) is agent-runnable when asked.

## Planning and documentation ownership

Roadmap, feature planning, PRDs, product specs, implementation plans, and task
breakdowns belong in Linear, not in this repository. When a feature needs a
spec or phased plan, create or update a Linear project document and Linear
issues in the `convergence` project. Do not add feature-roadmap files under
`docs/specs/` or elsewhere in the repo unless the user explicitly asks for a
repo-local artifact.

Repo documentation is reserved for durable engineering knowledge that code
authors and reviewers need while changing the codebase:

- ADRs for important architecture decisions and tradeoffs;
- architecture references, runbooks, and operational constraints;
- code-facing domain documentation that should version with implementation;
- agent instructions and issue-tracker conventions.

Rule of thumb: if the content describes what to build next, track it in Linear;
if it records a long-lived code or architecture decision, keep it in the repo.

## Prettier formatting

Always accept Prettier's reformatting. `npm run chaperone -- check --fix` runs Prettier
across the repo and may rewrite files that were committed unformatted on a
prior branch. When that happens:

- Treat the resulting whitespace/wrapping diff as part of your task and stage
  it. Do not assume the modifications belong to "someone else's WIP" and skip
  them.
- If the formatter touches files outside the scope of your change, commit
  those formatting fixes in a separate `chore: prettier` commit on the same
  branch rather than leaving them dirty in the working tree or reverting
  them.
- Never commit code that fails `npm run chaperone -- check` (no `--fix`). Run the
  non-fix variant before opening a PR if you suspect drift.

When modifying `apps/convergence/electron-builder.yml`, any `package:mac*`
script, or `.github/workflows/publish-mac-release.yml`, also run
`npm run package:mac:unsigned` locally (from the repo root) and confirm that
`apps/convergence/release/latest-mac.yml` still lists both the x64 and arm64 ZIPs under
`files[]`. Missing or incorrect entries break auto-update silently for
everyone on that arch — see `docs/runbook/auto-updates.md`.

## Architecture and File Organization

Durable repo source of truth:

- `docs/architecture/quick-reference.md`

It replaced the project spec and the phase-0 bootstrap spec, both deleted on
2026-06-01 (`git show 7ef9e546^:docs/specs/project-spec.md`,
`git show 7ef9e546^:docs/specs/phase-0-repo-bootstrap.md`).

### FSD-lite (renderer)

This repo follows FSD-lite for renderer code:

- layered slices: `app`, `widgets`, `features`, `entities`, `shared`
- one-way dependencies from higher layers to lower layers only
- cross-slice imports via each slice `index.ts` public API
- UI split by role: `*.container.tsx` for orchestration, `*.presentational.tsx` for render-only UI

### Required folder strategy

The app lives in the `apps/convergence` workspace; every path below is
relative to it. Organize renderer TypeScript code using these layers:

- `src/app`
- `src/shared`
- `src/entities`
- `src/features`
- `src/widgets`

Do not introduce long-term code under flat legacy roots such as `src/components`, `src/hooks`, or `src/lib`.

Electron and Node backend code should live outside the renderer tree:

- `electron/main`
- `electron/preload`
- `electron/backend`

### Required file naming conventions

Use these suffixes for new or migrated files:

- `*.presentational.tsx`: render-only component, props in -> JSX out
- `*.container.tsx`: state/effects/orchestration wrapper for UI
- `*.styles.ts`: styling constants and class maps only
- `*.api.ts`: IO boundaries in the renderer, including preload-exposed Electron APIs
- `*.service.ts`: side-effectful use-case orchestration
- `*.model.ts` or `use*.ts`: local state/domain logic
- `*.pure.ts`: pure utilities only
- `*.types.ts`: local types for a slice/feature

Electron backend modules should prefer focused files such as:

- `ipc.ts`
- `service.ts`
- `state.ts`
- `types.ts`
- `provider.ts`

### Building UI

The design system is its own package, `@convergence/ui` (`packages/ui`). Its
rules, R0–R12 (Marcin's UI rules of 1 Oct 2026), the motion table and the
checklist for a new part are in
[packages/ui/AGENTS.md](packages/ui/AGENTS.md); they hold in the app as much as
in the package.

- **Reuse before you build.** Search `@convergence/ui` (`src/index.ts`) and
  Storybook (`npm run storybook`) first. Compose parts before making one, and
  give a part a variant (with stories) rather than typing its recipe again.
- **Tokens only.** A colour, size, radius, shadow or duration is a token's
  utility: no hex, no Tailwind palette class, no arbitrary value (`w-[37px]`),
  no `dark:` in app code. A missing token goes into `packages/ui` first.
- **Duplicate twice, extract on the third copy.** The third copy of a class
  string or a block is a `@convergence/ui` part or a shared constant; a
  likeness that is a coincidence goes on the guard's allowlist with its reason.
- **Every part has stories**, beside it, and every story is a test with an
  accessibility check (`npm run test:stories`). A sub-part drawn only inside a
  bigger part's stories is listed as one (see the drift doc).
- **Check light, dark and reduced motion** in Storybook (the toolbars) before
  calling it done; a colour that is wrong in one theme is fixed in its token.
- **The gates.** The post-task commands above, `npm run test:stories` and
  `npm run chaperone -- check` among them. The design-system drift checks
  ([docs/checks/design-system-drift.md](docs/checks/design-system-drift.md))
  are errors: each fires where a feature builds by hand what
  `@convergence/ui` already has, and names the token or part to use instead.

### Presentational vs container rules

`*.presentational.tsx` files must not contain side-effectful orchestration:

- no `useEffect`, `useLayoutEffect`, or `useInsertionEffect`
- no `useState`, `useReducer`, `useContext` or `useImperativeHandle`, typed
  calls (`useState<T>(…)`) included: state lives in the container, which
  passes it down (Chaperone's `preset/presentational-no-stateful-hooks`)
- no direct Electron imports
- no direct filesystem, process, or network bootstrapping

`*.container.tsx` files:

- own side effects and state wiring
- compose presentational components and pass view models and handlers to them
- may render JSX directly when a separate presentational would be a hollow pass-through

### Import boundary rules

Renderer dependency directions:

- `app` -> `widgets`, `features`, `entities`, `shared`
- `widgets` -> `features`, `entities`, `shared`
- `features` -> `entities`, `shared`
- `entities` -> `shared`
- `shared` -> `shared`

Cross-slice imports must go through the slice `index.ts` public API. Avoid deep private imports across slices.

Renderer code must not import Electron directly except through approved API boundary files. Keep Electron access behind preload-exposed contracts and `*.api.ts` wrappers.

### Backend rules

Electron main-process and backend code should follow the same split discipline that Divergence used in Rust:

- keep app bootstrap thin
- keep IPC handlers thin
- keep state and persistence isolated from provider integrations
- isolate Claude Code and Codex adapters in dedicated provider modules
- keep project copy logic in dedicated services, not mixed into session runtime code

### Design pattern annotations

When intentionally applying a named architecture or design pattern, add a
short JSDoc comment at the pattern boundary: public class, interface, factory,
or composition function. The comment should name the pattern, describe the
domain role, and state why the boundary exists. Do not add pattern labels to
incidental code or inside method bodies; use them only where they reduce future
ambiguity.

### Product constraints for current phases

- Convergence is UI-first
- terminal support is out of scope for the first phases
- first-class providers are Claude Code and Codex
- project model starts as one repository root but must stay extendable to multi-repo projects
- project copy flows must support an ignored copy skip list like Divergence

### Migration behavior for agents

When adding new code, prefer landing the final intended architecture directly instead of creating throwaway legacy folders. If a shortcut would make the next phase harder, do not take it.

## Repo-local skills

When updating built-in provider model catalogs for Codex/OpenAI or Claude
Code/Anthropic, use the repo-local skill at
`.codex/skills/update-convergence-provider-models/SKILL.md`.
