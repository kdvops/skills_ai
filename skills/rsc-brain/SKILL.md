---
name: rsc-brain
description: Use when working on RSC Brain, agent memory, repository context, or operations that should be recorded in the shared project brain.
---

# RSC Brain

Use the RSC Brain MCP tools when available. Do not place authentication tokens or private connection details in this skill.

## Start

1. Get the current repository identity with `git remote get-url origin` when inside a repository.
2. Call `brain_resolve` with that repository URL, or select the configured `cerebro` brain when no repository applies.
3. Call `mem_context` for the resolved project.
4. Call `mem_search` before making a decision, using the task’s distinctive terms.

## During work

Save verified discoveries, decisions, corrections, and important pending work with `mem_save`. Never save secrets, tokens, passwords, private keys, or sensitive personal data.

## Finish

Before completing the task, call `mem_session_summary` with goal, done, discovered, decided, and pending. Close the brain session with `mem_session_end` when exposed.

## If unavailable

Continue the task without blocking on memory, but report the unavailable integration and document important information normally when appropriate.
