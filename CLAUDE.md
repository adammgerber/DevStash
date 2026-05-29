# DevStash

A developer knowledge hub for snippets, commands, prompts, notes, files, images, links, and custom types

@AGENTS.md

## Context Files

Read the following to get the full context of the project:

- @context/project-overview.md
- @context/coding-standards.md
- @context/ai-interaction.md
- @context/current-feature.md

## Stack

- Next.js 16.2.6, React 19, TypeScript 5 (strict mode)
- Tailwind CSS v4 — uses `@import "tailwindcss"` in CSS, no `tailwind.config.js`
- ESLint v9 flat config (`eslint.config.mjs`)

## Commands

```
npm run dev      # dev server
npm run build    # production build
npm run lint     # eslint (v9 flat config)
```

## Code style

- Path alias: `@/*` → `./src/*`
- No Prettier — formatting via ESLint only
- TypeScript strict mode is on; avoid `any`
