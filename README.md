# Slotly Project

React + Express monorepo powered by pnpm workspaces.

## Requirements

- Node.js LTS
- pnpm
- Git

## Getting Started

### 1. Clone the repository

```bash
git clone <repository-url>
cd slt-project
```

### 2. Install pnpm

```bash
npm install -g pnpm
```

### 3. Install dependencies

```bash
pnpm install
```

### 4. Configure environment variables

Create the required `.env` files based on the provided environment examples.

### 5. Start the applications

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
| pnpm format       | Format source files        |
| pnpm format:check | Check formatting           |
