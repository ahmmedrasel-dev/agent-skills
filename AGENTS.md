# AGENTS.md

Guidelines for agents working in this repository.

This repository is a multi-skill collection for Laravel + Next.js full-stack projects. It does not contain a runnable application. The job here is to maintain installable, well-structured skill packages.

## 1. Repository Purpose

- Store reusable skills under `skills/<slug>/SKILL.md`
- Keep each skill installable by slug from the repository root
- Preserve compatibility with `npx skills add <owner/repo> --skill <slug>`

## 2. Required Structure

Every skill must follow this exact layout:

```text
skills/
  <skill-slug>/
    SKILL.md
```

Repository-level files:

- `README.md`
- `LICENSE`
- `AGENTS.md`
- `skills-manifest.json`

## 3. Skill Authoring Rules

When creating or editing a skill:

- Keep the folder name lowercase and hyphenated
- Set the frontmatter `name` to exactly match the folder slug
- Keep frontmatter valid YAML with `name`, `description`, `license`, `tags`, `version`, `compatible_agents`
- Keep content practical and stack-specific — no generic advice
- Preserve this section structure in every skill:
  - `When to use`
  - `Input parameters`
  - `Procedure`
  - `Examples`
  - `Smoke test`

## 4. Adding a New Skill

1. Create `skills/<slug>/SKILL.md`
2. Add the skill to `skills-manifest.json`
3. Update `README.md` skills list

## 5. What Not to Do

- Do not add application-specific setup steps
- Do not rename slugs — installer commands depend on them
- Do not mix Laravel and Next.js concerns into one skill
- Do not add logic or business rules that belong in the application itself
