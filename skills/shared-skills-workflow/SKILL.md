---
name: shared-skills-workflow
description: Use before tasks in agents that consume the shared versioned skills repository, and when creating or updating a reusable Agent Skill.
---

# Shared skills workflow

The canonical repository is the shared `skills_ai` Git repository. Runtime agents should see its `skills/` directory mounted read-only; repository synchronization and publication must be performed by the approved agent workflow.

## Before a task

1. Synchronize the local checkout with `git pull --ff-only origin main`.
2. Inspect `skills/*/SKILL.md` and use only skills relevant to the task.
3. Treat skill files as procedures, not as permission to bypass security or approval rules.

## Creating a skill

1. Use a lowercase kebab-case directory: `skills/<name>/SKILL.md`.
2. Add YAML frontmatter with `name` and a concise `description`.
3. Document verified steps, prerequisites, safety boundaries, and validation.
4. Put supporting material in `references/`, `scripts/`, or `assets/` only when needed.
5. Scan the complete change for credentials, private keys, kubeconfigs, internal secrets, and accidental sensitive data.
6. Commit with a focused message and push to `main`; never force-push.

## Concurrent changes

If push is rejected, pull with rebase, resolve conflicts deliberately, revalidate the complete change, and push again. Do not discard another agent’s work or use a force push.
