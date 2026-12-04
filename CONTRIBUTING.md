# Contributing shared Agent Skills

## Standard

Skills use the open Agent Skills format: one directory per skill under `skills/<name>/`, with a required `SKILL.md`.

The file starts with YAML frontmatter containing `name` and `description`, followed by Markdown instructions. Keep procedures reusable, concrete, and safe.

## Workflow

1. Pull `main` with fast-forward-only before starting.
2. Review relevant skills before deciding how to work.
3. Add or update a skill only after the procedure is verified and reusable.
4. Never commit credentials, tokens, private keys, kubeconfigs, or sensitive host data.
5. Validate the changed files, commit with a focused message, and push immediately.
6. Never force-push. If the remote changed, rebase or merge safely and retry.

## Naming

Use lowercase kebab-case names. Keep each skill focused; split unrelated procedures into separate skills.
