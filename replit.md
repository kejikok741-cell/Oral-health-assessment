# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)

## Artifacts

### แบบประเมินสุขภาพช่องปาก (oral-health-assessment)
- **Type**: React + Vite (frontend-only, no backend)
- **Path**: `/`
- **Description**: Thai oral health self-assessment questionnaire with 16 questions across 5 sections
- **Sections**: Pain, Oral Hygiene, Gum Health, Diet, Lifestyle
- **Features**: Step-by-step questions, section progress, animated transitions, risk scoring, detailed results with recommendations
- **Tech**: React, Wouter routing, Framer Motion, Tailwind CSS, Shadcn UI components

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.
