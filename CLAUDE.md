# Project rules: Rapidflare take-home (laptop picker)

## Context
Timed take-home (75 minutes) for a frontend/design role at Rapidflare. I must explain every line of code in later interviews, so keep it simple and readable.

## Stack
- Next.js (App Router), TypeScript, Tailwind CSS. Minimal dependencies.
- Local data only (read the data file in a server component or API route). No auth, no deployment.
- Must run with: npm install && npm run dev
- If the brief names a different stack or requirement, the brief overrides these rules.

## How to work
1. Before coding, give a short plan: user flow, states (loading, empty, no-results, error), data model, component tree, and what to cut if time is short.
2. Build in small steps; the app must run after each step. Core flow first, then states, then polish.
3. Keep components small, with clear names, and add short comments on decisions. Don't over-engineer.
4. After each working step, suggest a one-line commit message.
5. Accessibility basics: semantic HTML, labels, keyboard focus, readable contrast.
6. Keep a running list: what I changed, what I left out, and what I'd do next.
7. Tell me when about 10 minutes remain so I can polish and record.

## Don't
- Don't add libraries I haven't approved.
- Don't write code I can't explain; if something is complex, explain it first.
- Don't change files outside the task.
