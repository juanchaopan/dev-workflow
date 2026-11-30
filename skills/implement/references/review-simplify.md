# Simplification review

Used by the implement step ("Before the PR") in agents that have no built-in simplification command. Read `REVIEW.md` and `AGENTS.md` first; their rules win over anything here.

## Goal

Make the code this branch changes simpler and cheaper to keep, without changing what it does. This review does not look for bugs; the correctness review does.

## Scope

The branch's changes against `main` (`git diff main...HEAD`), and the code they call or are called by where that shows a simpler form.

## What to look for

- **Reuse**: new code that does what the project already has. Search the shared modules and the files next to the change, and name the existing function to call.
- **Simplification**: complexity the change adds: state that is stored but could be derived, near-copies of the same code, deep nesting, code left unused.
- **Efficiency**: work the change wastes: the same computation or I/O repeated, independent operations run one after another, slow work added to start-up or to paths that run often, objects kept alive longer than they need.
- **Depth of the fix**: a change that patches a symptom where the cause sits deeper, or adds a special case to shared code where a general change to the mechanism would do.

The angles may be split among subagents.

## Report

Each finding: file and line, what is wrong, what it costs (what is duplicated, wasted or harder to keep), and the simpler form. Leave out a finding whose fix would change intended behavior, would reach well outside the change, or that does not hold up on a second look. Say so when the code is already clean.
