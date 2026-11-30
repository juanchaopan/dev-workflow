# Security review

Used by the implement step ("Before the PR") in agents that have no built-in security review. Read `REVIEW.md` and `AGENTS.md` first; their rules win over anything here.

## Goal

Find the security weaknesses this branch brings in: injection of any kind, broken authentication or authorization, secrets or personal data exposed in code, logs or responses, unsafe handling of input such as paths, URLs, uploads and serialized data, misused cryptography, and new dependencies or settings that open a hole.

## Scope

The branch's changes against `main` (`git diff main...HEAD`), and the code they reach, as far as needed to show how a weakness is used.

## Report

Each finding: file and line, the weakness, how an attacker would use it, and how severe it is. Leave out what an attacker cannot reach and issues the change did not bring in. Say so when nothing is found.
