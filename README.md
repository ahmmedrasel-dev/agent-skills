# Agent Skills

[![License](https://img.shields.io/github/license/YOUR_USERNAME/agent-skills?style=flat-square)](LICENSE)

Agent skills for full-stack projects using **Laravel 11** (REST API) and **Next.js 14+** (App Router). Covers architecture conventions, design patterns, and code review guidance.

## Skills

### `laravel-architecture`

Guides Laravel 11 REST API projects using the Service + Repository + DTO pattern. Covers project structure, migration conventions, model design, repository/service/DTO layers, API Resources, and route organization.

### `nextjs-architecture`

Guides Next.js 14+ App Router projects consuming a Laravel API. Covers module-based folder structure, server vs client component strategy, native fetch with caching/revalidation, Server Actions for mutations, TanStack Query for interactive data, and Zustand for UI state.

## Installation

### Install all skills

```bash
npx skills add YOUR_USERNAME/agent-skills
```

### Install a single skill

```bash
# Laravel only
npx skills add YOUR_USERNAME/agent-skills --skill laravel-architecture

# Next.js only
npx skills add YOUR_USERNAME/agent-skills --skill nextjs-architecture
```

### Manual install (project-level)

**VS Code / Claude Code:**
```bash
mkdir -p .claude/skills/
git clone https://github.com/YOUR_USERNAME/agent-skills.git /tmp/agent-skills
cp -r /tmp/agent-skills/skills/laravel-architecture .claude/skills/
cp -r /tmp/agent-skills/skills/nextjs-architecture .claude/skills/
```

**Google Antigravity:**
```bash
mkdir -p .agent/skills/
git clone https://github.com/YOUR_USERNAME/agent-skills.git /tmp/agent-skills
cp -r /tmp/agent-skills/skills/laravel-architecture .agent/skills/
cp -r /tmp/agent-skills/skills/nextjs-architecture .agent/skills/
```

## Repository Layout

```text
skills/
  laravel-architecture/
    SKILL.md
  nextjs-architecture/
    SKILL.md
skills-manifest.json
```

## Stack

- **Backend**: Laravel 11, PHP 8.2+, MySQL, spatie/laravel-permission, Sanctum
- **Frontend**: Next.js 14+, TypeScript, Tailwind CSS, TanStack Query, Zustand, Shadcn/ui

## License

[MIT](LICENSE)
