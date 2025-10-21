# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Next.js 15 application using the App Router architecture, React 19, TypeScript, and Tailwind CSS v4. The project was bootstrapped with `create-next-app` and is configured for deployment on Vercel.

## Development Commands

**Start development server:**
```bash
npm run dev
```
- Uses Turbopack (`--turbopack` flag) for faster development builds
- Server runs at http://localhost:3000
- Hot reload is enabled - changes auto-update

**Build for production:**
```bash
npm run build
```

**Start production server:**
```bash
npm start
```

**Lint code:**
```bash
npm run lint
```
- Uses ESLint with `next/core-web-vitals` and `next/typescript` configs

## Architecture

**App Router Structure:**
- Main application code lives in `src/app/`
- `src/app/layout.tsx` - Root layout with font configuration (Geist Sans and Geist Mono)
- `src/app/page.tsx` - Home page component
- `src/app/globals.css` - Global styles with Tailwind directives

**Path Aliases:**
- `@/*` maps to `./src/*` (configured in tsconfig.json:22)
- Use `@/` prefix for imports from the src directory

**Styling:**
- Tailwind CSS v4 with PostCSS
- Global styles in `src/app/globals.css`
- Font variables: `--font-geist-sans` and `--font-geist-mono`

**TypeScript Configuration:**
- Strict mode enabled
- Target: ES2017
- Module resolution: bundler

**Static Assets:**
- Place static files in `public/` directory
- Access in code via root path (e.g., `/next.svg`)

## Key Configuration Files

- `next.config.ts` - Next.js configuration
- `tsconfig.json` - TypeScript compiler options and path aliases
- `eslint.config.mjs` - ESLint configuration using flat config format
- `postcss.config.mjs` - PostCSS configuration for Tailwind
- `tailwindcss` v4 configuration (in `globals.css` using CSS layers)
