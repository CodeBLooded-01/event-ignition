# NovaFest — Event Landing Page

**Repository:** `event-ignition`

A responsive, neon-inspired event landing page concept for a music and entertainment festival. The interface is organized into focused sections that guide visitors from the event introduction through lineup and schedule information to ticket details and contact information.

## Highlights

- **Navigation and hero:** Event introduction and primary navigation.
- **Lineup:** Dedicated section for featured performers.
- **Schedule:** Event programme layout.
- **Experience:** Highlights the festival experience.
- **Tickets:** Ticket information and calls to action presented in the UI.
- **FAQ and contact:** Visitor information and contact sections.
- **Responsive visual design:** Dark, neon-inspired styling with reusable UI components.

## Tech Stack

- React 18
- TypeScript
- Vite
- Tailwind CSS
- shadcn/ui and Radix UI components
- React Router
- TanStack Query
- Vitest

## Run Locally

### 1. Clone the repository

```bash
git clone https://github.com/CodeBLooded-01/event-ignition.git
cd event-ignition
```

### 2. Install dependencies

```bash
npm install
```

### 3. Start the development server

```bash
npm run dev
```

Vite will print the local development URL in the terminal.

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create a production build |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |
| `npm test` | Run the Vitest test suite |

## Project Structure

```text
src/
├── components/   # Reusable page and UI components
├── hooks/        # React hooks
├── lib/          # Shared utilities
├── pages/        # Page-level components
├── test/         # Test setup and tests
├── App.tsx
└── main.tsx
```

## Current Scope

This repository documents the **frontend experience**. The ticket section is a user-interface component; a production ticketing system, payment processing, event inventory, and backend APIs are not documented as part of the current codebase.

The test setup currently contains a starter example. Add component and user-flow tests as the application grows.
