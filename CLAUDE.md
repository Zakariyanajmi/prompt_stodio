# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev      # Start development server on http://localhost:3000
npm run build    # Production build
npm run lint     # Run ESLint
```

There are no tests configured yet. TypeScript type-checking runs implicitly via the Next.js build.

## Stack

- **Next.js 16** with the App Router (`src/app/`)
- **React 19**
- **TypeScript** (strict mode, path alias `@/*` → `src/*`)
- **Tailwind CSS v4** — configured via `@import "tailwindcss"` in `globals.css` and PostCSS; no `tailwind.config.*` file
- **Geist** font family (sans + mono) loaded via `next/font/google`, exposed as CSS variables `--font-geist-sans` / `--font-geist-mono`

## Architecture

The project is a minimal Next.js App Router scaffold. All application code lives under `src/app/`:

- `layout.tsx` — root layout; sets up HTML shell, font variables, and global CSS
- `page.tsx` — home route (`/`)
- `globals.css` — global styles; defines `--background` / `--foreground` CSS variables with dark-mode overrides, and wires Tailwind

CSS custom properties (`--background`, `--foreground`) are mapped into Tailwind's theme as `--color-background` / `--color-foreground` via the `@theme inline` block in `globals.css`, making them available as `bg-background`, `text-foreground`, etc.

New routes go in `src/app/<route>/page.tsx`. Shared UI components should live in `src/components/`. Server Actions go in `src/app/actions/` or co-located `actions.ts` files.
