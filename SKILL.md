---
name: fresh-start-build
description: Staged workflow for building a complex new project with agents - spec interview, interactive HTML mockups, piece-by-piece build, iterate, restart if it drifts. Use when the user starts a new non-trivial app, product or system from scratch, says "build X" with a big scope, or asks how to approach a large greenfield build. Never one-shot from a spec or prompt.
---

# Spec → Mockup → Build

One-shotting from a spec (or worse, a prompt) is still bad, even when the model can do it. Work in stages and get the user's sign-off at each gate before moving on.

Keep artifacts in the project: `docs/SPEC.md`, `docs/mockups/*.html`, `docs/PLAN.md`.

## 1. Spec interview (you write the spec, the user doesn't)
- The user does not have a spec. Producing it is your job. Never ask them to paste or write one.
- Open with one short, plain question, like "What do you want to build?" Don't explain the stages or list files first.
- Then lead the interview. Ask 1-3 questions at a time, each building on the last answer, and give concrete options or your best guess when you can ("Is this just for you, or for a team?"). Cover who it's for, the core flows, data, edge cases, constraints and non-goals, in that rough order. Stop once you could build the mockups without guessing at anything important.
- If the user already gave a spec or description, ask only about what it leaves vague or contradicts.
- Draft `docs/SPEC.md` from the answers and show it. **Gate:** the user confirms the spec.

## 2. Interactive HTML mockups
- Build clickable, self-contained HTML mockups (no backend, fake data) covering the core flows and the visual design.
- Iterate with the user until it "feels good". Expect several rounds; change the mockup, not the spec, for pure feel/design tweaks, and update the spec when a real requirement changes.
- **Gate:** the user says the mockups are right.

## 3. Break down and build piece by piece
- With spec + mockups as context, write `docs/PLAN.md`: small vertical slices, each independently buildable and verifiable, ordered by dependency (foundation → core flow → the rest).
- Build one slice at a time. After each: run it/test it, show the user, then continue. Don't start slice N+1 on a broken slice N.

## 4. Iterate as needed
- Feed what you learn back: fix the slice, update PLAN.md, and update SPEC.md if a requirement actually changed.

## 5. If it diverges too much, throw it out
- Signs: patches stacking on patches, the code no longer matches the mockups, the plan keeps being rewritten.
- Don't sink more effort. Say so, add what was learned to SPEC.md (and mockups if needed), then restart the build from stage 3 with the new information. Rebuilding with better context is cheaper than rescuing a drifted codebase.

## Rules
- Never skip to code because "the spec is clear enough" or the model could do it in one go.
- Ask, don't assume, when a gate decision is the user's.
- Keep each stage's output small enough for the user to actually review.
