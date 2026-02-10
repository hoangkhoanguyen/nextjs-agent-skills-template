---
name: project-base-nextjs-stack
description: Bootstrap a Next.js project base using the predefined tech stack and folder structure of this repository. Use when initializing or realigning a project to these conventions (Next.js App Router, TypeScript strict, Tailwind CSS without tailwind.config.js, shadcn/ui, Zustand, React Query, Drizzle, Postgres, S3, Imagekit, and the src/app-components-features-lib-server layout).
---

# Project Base – Next.js Stack

## When to Use This Skill

Use this skill whenever:

- The user asks to **create a new base project** or **rebase this repo** according to the **standard tech stack** and **project structure**.
- The current project looks inconsistent with:
  - `.cursor/rules/tech-stack.mdc`
  - `.cursor/rules/project-structure.mdc`

Always prefer **updating the existing project** to match these rules instead of inventing a new structure.

<!-- ## High-Level Responsibilities

When this skill is active, the agent should:

1. **Respect the rules** in:
   - `.cursor/rules/tech-stack.mdc`
   - `.cursor/rules/project-structure.mdc`
   - `.cursor/rules/development-workflow-guide.mdc`
   - `.cursor/rules/naming-conventions.mdc`
2. **Bootstrap or align** the project with:
   - Tech stack: Next.js (App Router), React, TypeScript strict
   - Styling: Tailwind CSS (no `tailwind.config.js`, CSS-first via `globals.css`)
   - UI: `shadcn/ui`, `lucide-react`
   - Data/state: Axios instance + interceptors, Zustand, React Query, Context API, React Hook Form
   - Backend: Postgres + Drizzle
   - Infra: Docker (standalone), S3 + Imagekit
3. **Enforce project structure** under `src/`:
   - `app/`, `components/`, `features/`, `types/`, `constants/`, `styles/`, `hooks/`, `lib/`, `server/`, `providers/` -->

## Workflow – Bootstrapping a New Project

Follow this checklist when creating or realigning a project base.

### 1. Initialize the Next.js + TypeScript App

1. Use **Next.js App Router** with TypeScript with project name as `eros-admin`:
   - Prefer the latest `create-next-app` with `--ts` and app directory enabled.
2. Ensure:
   - `src/` folder exists.
   - App routes live in `src/app`.

Do **not** introduce alternative frameworks or routing systems.

### 2. Set Up the Required Folder Structure

Ensure the following top-level layout under `src/` (create any missing folders):

- `app/`
- `components/`
- `features/`
- `types/`
- `constants/`
- `styles/`
- `hooks/`
- `lib/`
- `server/`
- `providers/`

Inside these, follow the documented rules from `.cursor/rules/project-structure.mdc`. Examples:

- `src/components/ui`: atomic UI components (e.g. shadcn components) with an `index.ts` re-export.
- `src/components/common`: shared layout and composite UI (header, footer, sidebar, filters, etc.).
- `src/features/[feature-name]`: feature-specific components, hooks, utils, mappings, etc.
- `src/lib`: low-level libraries and SDK setup (Axios instance, S3, Imagekit, Drizzle client, env, zod, etc.) with **no business logic**.
- `src/server`: database, services and server actions.

### 3. Wire Up the Tech Stack

When configuring libraries, always:

- Centralize third-party setup in `src/lib`.
- Follow `.cursor/rules/development-workflow-guide.mdc`:
  - Do **not** instantiate SDKs or axios clients directly in components or services.
  - Reuse instances exported from `src/lib`.

Key expectations:

- **Axios**: create an axios instance with interceptors in `src/lib` (e.g. `axios.ts`) and reuse it everywhere.
- **State**: configure Zustand stores and React Query providers under `src/providers` and feature folders as needed.
- **Forms**: use React Hook Form for form handling instead of custom uncontrolled logic.
- **Database**: configure Drizzle + Postgres connection and schemas under `src/server/database` (or equivalent), respecting snake_case table/column naming.
- **Storage & CDN**: configure S3 + Imagekit clients under `src/lib`, keeping them free of business logic.

### 4. Styling & UI

- Use **Tailwind CSS** in **CSS-first mode**:
  - No `tailwind.config.js`.
  - Use `@theme` and utilities in `src/styles` / `src/app/globals.css`.
- Use `shadcn/ui` and `lucide-react` for UI primitives and icons.
- Keep UI base components in `src/components/ui` and export them via `index.ts`.

Always ensure the UI respects any additional rules defined in `.cursor/rules/ui-ux-guidelines.mdc` if present.

### 5. Naming & Conventions

Always follow `.cursor/rules/naming-conventions.mdc`. In particular:

- **Source files**: kebab-case or PascalCase for React components (e.g. `auth-service.ts`, `UserCard.tsx`).
- **Database**: tables and columns in snake_case, plural table names, `id` as primary key, `[singular_table_name]_id` for foreign keys.
- **Special suffixes**:
  - `*.action.ts` for server actions
  - `*.constant.ts` for constants
  - `*.type.ts` for types
  - `*.util.ts` for utilities
  - `*.hook.ts` for hooks
  - `*.service.ts` for services
  - `*.model.ts` for models
  - `*.validator.ts` for validators
  - `*.filter.ts` for filters

## Agent Checklist (Copy & Use)

When this skill is active, copy this checklist and tick items as you go:

```markdown
Task Progress:

- [ ] Confirm Next.js App Router + TypeScript strict are enabled
- [ ] Ensure `src/app` is the routing root
- [ ] Create/verify `src/components`, `src/features`, `src/lib`, `src/server`, `src/styles`, `src/hooks`, `src/types`, `src/constants`, `src/providers`
- [ ] Configure Tailwind CSS without `tailwind.config.js` (CSS-first in `globals.css`/`styles`)
- [ ] Set up shadcn/ui and lucide-react with base UI in `src/components/ui`
- [ ] Initialize Axios instance with interceptors in `src/lib`
- [ ] Prepare React Query + Zustand + context providers in `src/providers`
- [ ] Configure Drizzle + Postgres under `src/server` following DB naming rules
- [ ] Configure S3 + Imagekit clients in `src/lib`
- [ ] Verify file naming and suffixes follow `.cursor/rules/naming-conventions.mdc`
- [ ] Re-scan `.cursor/rules/*` to ensure compliance before finishing
```

## Examples of When to Apply

- The user says: _“Tạo base project theo tech stack chuẩn của repo này”_.
- The user clones this repository and says: _“Đồng bộ lại cấu trúc cho đúng chuẩn”_.
- The user asks for boilerplate for a new feature but the folder structure under `src/` is missing or inconsistent with the documented layout.

In all these cases, first align the project with this skill and the `.cursor/rules/*` documents, then implement any additional feature logic.
