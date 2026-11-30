# Correctness review

Used by the implement step ("Before the PR") in agents that have no built-in correctness review at levels. Read `REVIEW.md` and `AGENTS.md` first; their rules win over anything here.

## Goal

Find the bugs this branch brings in: wrong results, crashes, lost or corrupted data, broken contracts with callers, errors handled badly, edge cases and concurrent use that go wrong. Also find clear breaks of the rules in `REVIEW.md` and `AGENTS.md`, quoting the rule.

## Scope

The branch's changes against `main` (`git diff main...HEAD`), and the code they depend on or that depends on them, as far as needed to show a bug.

## Levels

The architecture sets the level. A higher level looks from more angles, keeps less certain findings and costs more.

| Level | How it looks | What it reports |
|---|---|---|
| `low` | One pass over the change | Only findings it is sure of, at most 5 |
| `medium` | Separate subagents, each from one angle: logic and edge cases; errors and resources; state and concurrency; contracts with callers and data | Findings it is sure of, at most 10 |
| `high` | The same angles, and each finding checked again by a new agent that tries to disprove it | Findings that survive the check, at most 20 |
| `xhigh` | More angles, as the change needs: security-relevant logic, performance that breaks behavior, migrations and stored data, the rules in `REVIEW.md` | Findings that survive the check, at most 30 |
| `max` | Every angle above, each finding checked again | Every finding that survives, with no limit; less certain ones marked as such |

## Report

Each finding: file and line, what goes wrong, and the concrete input or state that makes it happen. A finding that cannot name one is left out. Order the findings by how much harm they do. Say so when nothing is found.
