# AGENTS.md — Reference Next.js frontend

## Repository role

This repository is the active Next.js frontend maintenance target for the original Request-Form System.

- Read `D:\Request-Form\PROJECT_HANDOFF.md` and `D:\Request-Form\learning\PROGRESS.md` before starting a task.
- Treat `D:\Request-Form\rebuild\request-form-next-js-v2` as a completed, read-only comparison baseline. Reuse a proven idea or behavior only after adapting it to this repository's architecture.
- This repository currently targets Next.js `15.3.1`, React `^19.1.0`, Axios `^1.9.0`, and the App Router. Do not apply Next.js 16 or OpenNext-specific code mechanically.
- Preserve the untracked root `env.local` file. It may contain local credentials: do not read, edit, print, stage, or commit it.

## Working agreement

- Default to Mentor Mode: explain one manageable task, its reason, exact files, and a focused verification step. The learner normally writes the application code.
- Edit application code only when the user explicitly asks for implementation or a fix. A request to inspect, explain, plan, or review is read-only.
- Before editing, inspect the relevant route, layout, context, component, API helper, types, and matching Laravel contract. Verify current behavior in source.
- Make the smallest compatible change. Do not bulk-copy the rebuild, restructure unrelated UI, or silently change business rules, API contracts, roles, request calculations, approval order, or user-visible outcomes.
- Preserve unrelated working-tree changes. Do not commit, push, merge, rebase, reset, or switch branches unless the user explicitly requests it.

## Authentication, authorization, and API use

- Treat browser state and API responses as untrusted. Laravel is the security and authorization boundary; frontend role checks exist for routing and UX only.
- Preserve the current Sanctum credential flow and Axios `withCredentials` behavior unless an explicit auth migration is approved. Do not introduce new authentication tokens in `localStorage` or `sessionStorage`.
- Existing legacy token or print-data storage must not be expanded casually. Assess it as a focused maintenance task before changing compatibility-sensitive behavior.
- Do not expose secrets through `NEXT_PUBLIC_*`, client bundles, console output, URLs, or error messages. Only genuinely public configuration belongs in browser-visible environment variables.
- Keep server and client API base URL handling consistent with the current architecture. Do not permit user-controlled upstream URLs or arbitrary proxy targets.
- Validate role and session state at the strongest available route boundary, but never rely on hidden links or disabled controls as authorization.

## React and UI safety

- Prefer Server Components unless browser state, effects, or event handlers require a Client Component. Keep client boundaries small.
- Never render untrusted HTML with `dangerouslySetInnerHTML` without an approved sanitizer and a demonstrated need.
- Validate external links, redirects, attachment URLs, request IDs, and route parameters before use. Do not construct private storage URLs from backend paths.
- Preserve accessibility, keyboard behavior, labels, focus handling, loading and error states, and responsive layouts. Wide tables or controls must remain usable on small screens, usually through deliberate horizontal scrolling.
- Avoid hydration-dependent output that differs between server and first client render. Keep browser-only APIs inside client code and appropriate lifecycle boundaries.
- Runtime-check important API payloads before using nested fields. Map server validation and authorization errors without exposing stack traces or internal messages.

## Dependencies and framework conventions

- Do not install or upgrade npm packages, Next.js, React, TypeScript, or deployment adapters without explicit approval.
- Before changing framework configuration or advanced App Router behavior, consult the documentation shipped with the installed Next.js version when available.
- Reuse existing components, contexts, API helpers, styling conventions, and types before adding abstractions or dependencies.
- Do not add a new global state library, form library, chart library, or UI system for a problem the current stack can solve simply.

## Verification

- Run the narrowest relevant check first. For ordinary frontend changes, use the existing lint and TypeScript/build commands that are compatible with this repository, then add focused manual browser checks for the changed flow.
- Test affected roles, authorization failures, loading, empty, validation, server-error, desktop, and mobile states in proportion to the change.
- When a frontend fix depends on backend behavior, verify the actual Laravel route and response contract rather than mocking an assumed shape.
- Report exact commands and outcomes. If a check cannot run, state why instead of claiming it passed.

