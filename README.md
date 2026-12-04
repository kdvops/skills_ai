# Shared Agent Skills

Versioned shared skills for OpenClaw, Hermes and compatible agents.

## Layout

Each skill lives under skills/<name>/SKILL.md and follows the open Agent Skills format:

- YAML frontmatter with name and description.
- Markdown instructions in the body.
- Optional references/, scripts/, and assets/ directories.

## Agent workflow

1. Pull main before starting work.
2. Search relevant skill directories before deciding how to work.
3. Create or update a skill only when the procedure is reusable and verified.
4. Run local validation checks.
5. Commit with a focused message and push immediately.

Do not store passwords, tokens, private keys, kubeconfigs, or other secrets in this repository.
