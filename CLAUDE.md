# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

DevCoach is a Next.js 16 application built with React 19, TypeScript, and TailwindCSS v4. It uses shadcn/ui components (Radix Nova style) and includes a curated set of pre-built UI components.

## Development Commands

### Running the development server
```bash
npm run dev
```
Opens the app at http://localhost:3000 with hot reload support.

### Building for production
```bash
npm run build
```
Creates an optimized production build in the `.next` directory.

### Running production build locally
```bash
npm start
```
Serves the production build locally.

### Linting
```bash
npm run lint
```
Runs ESLint with Next.js TypeScript rules. Uses the flat config format (ESLint 9).

## Architecture

### Directory Structure

- **`/app`** - Next.js App Router pages and layout
  - `layout.tsx` - Root layout with font configuration (Geist, Inter)
  - `page.tsx` - Home page
  - `globals.css` - Global TailwindCSS styles

- **`/components`** - React components
  - `/ui` - shadcn/ui component library (pre-built, copy-paste components)
  - Other reusable components like `example.tsx`, `component-example.tsx`

- **`/lib`** - Utility functions
  - `utils.ts` - Contains `cn()` helper (combines clsx and tailwind-merge for className merging)

- **`/public`** - Static assets (SVGs, favicon)

### Key Configuration Files

- **`tsconfig.json`** - TypeScript strict mode enabled, path alias `@/*` points to root
- **`next.config.ts`** - Minimal Next.js configuration
- **`postcss.config.mjs`** - Uses `@tailwindcss/postcss` for TailwindCSS v4
- **`components.json`** - shadcn/ui configuration
  - Style: Radix Nova
  - Icon library: Lucide
  - RSC enabled (React Server Components)
  - Base color: neutral with CSS variables

## Key Dependencies & Their Purpose

- **Next.js 16** - React framework with App Router
- **React 19** - Latest React version with new features
- **TailwindCSS 4** - CSS utility framework (using new @tailwindcss/postcss)
- **shadcn/ui** - High-quality React component library (Radix-based)
- **Radix UI** - Unstyled accessible component primitives
- **Base UI** - Open-source UI components
- **Lucide React** - Icon library
- **clsx + tailwind-merge** - Utility for conditional className merging (via `cn()` helper)

## Development Notes

### Component Structure
- UI components follow shadcn/ui patterns and are located in `/components/ui`
- These are production-ready, copy-paste components with Radix Nova styling
- Use the `cn()` utility from `/lib/utils.ts` for conditional classNames

### Styling
- TailwindCSS v4 with PostCSS integration
- CSS variables for theming (configured in components.json)
- All CSS conventions follow TailwindCSS utility-first approach

### Linting & Type Safety
- ESLint 9 with Next.js and TypeScript rules enabled
- Strict TypeScript mode enforced
- Run `npm run lint` before committing to catch issues

### Path Aliases
- Use `@/` prefix for imports (equivalent to project root)
  - Example: `import { cn } from "@/lib/utils"`
  - Example: `import Button from "@/components/ui/button"`

## Adding New Components

New shadcn/ui components can be added to `/components/ui` by:
1. Following the existing component patterns in the `/components/ui` directory
2. Ensuring they use the `cn()` utility for className merging
3. Maintaining consistency with Radix Nova styling
