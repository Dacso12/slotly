# Slotly Project


React + Express monorepo powered by pnpm workspaces.

## Requirements

- Node.js 22.17.1
- pnpm 12.29.0 (managed by Corepack)
- Git

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Dacso12/slotly.git
cd slotly
```

### 2. Install dependencies

```bash
corepack enable
pnpm install
```

### 3. Start the applications

```bash
pnpm dev
```

Frontend: http://localhost:5173

Backend: http://localhost:3000

## Available Commands

| Command           | Description                |
| ----------------- | -------------------------- |
| pnpm dev          | Start frontend and backend |
| pnpm build        | Build applications         |
| pnpm lint         | Run ESLint                 |
| pnpm typecheck    | Run TypeScript checks      |
| pnpm test         | Run tests                  |
| pnpm format       | Format source files        |
| pnpm format:check | Check formatting           |
