# Code Hub

> [Illustrated case study](https://github.com/3bdomos2afa/3bdomos2afa/blob/main/work/code-hub.md): what the project does, implementation choices and links into the source.

![React](https://img.shields.io/badge/React-61DAFB?style=flat) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat) ![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat) [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

An interactive hub for learning to code: practice challenges, a built-in code playground, and a library of programming books, with user accounts and an admin dashboard.

## Features

- Coding challenges with difficulty levels and detail pages
- In-browser code playground
- Programming books library
- Authentication and user profiles (Supabase)
- Admin dashboard for managing challenges and books

## How the project is organized

| Area | Technology | Implementation |
| :--- | :--- | :--- |
| Front end | TypeScript, React, Vite | Page-based UI for challenges, courses, lessons, books, profiles, a leaderboard and the playground |
| Navigation and UI | React Router, Tailwind CSS, shadcn/ui | Routes and reusable components for each learning area |
| Data and accounts | Supabase, TanStack Query | Authentication and app data; availability depends on the configured backend |

Start with [the route map](src/App.tsx), browse the [page components](src/pages), or see [the Supabase integration](src/integrations/supabase). A successful front-end build does not verify live account access or backend permissions.

## Preview

![Local production build preview](docs/preview.svg)

## Tech stack

- React + TypeScript + Vite
- Tailwind CSS + shadcn/ui
- Supabase (auth and database)

## Run locally

```bash
npm install
npm run dev
```

The Supabase project URL and anon key are already in `src/integrations/supabase/client.ts`, but the backend must still be available and configured for your deployment. For your own copy, use your own Supabase project and policies. Never put a service-role key in browser code.

## Build check

```bash
npm ci --ignore-scripts
npm run build
```

A GitHub Actions build workflow is included. The production build was checked locally with Node.js 22.