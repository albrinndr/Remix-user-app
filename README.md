# Remix Todo App

A simple full-stack todo application built with Remix, Prisma, SQLite, React, TypeScript, and Tailwind CSS. Users can add todo items and delete existing items.

## Features

- View all todo items
- Add a todo item
- Delete a todo item
- Server-side Remix loaders and actions
- SQLite persistence through Prisma

## Tech Stack

- [Remix](https://remix.run/) 2
- [React](https://react.dev/) 18
- [TypeScript](https://www.typescriptlang.org/)
- [Prisma](https://www.prisma.io/) 5
- [SQLite](https://sqlite.org/)
- [Tailwind CSS](https://tailwindcss.com/)

## Prerequisites

- Node.js 18 or newer
- npm

## Getting Started

### 1. Install dependencies

```sh
npm install
```

### 2. Configure the database

Create a `.env` file in the project root:

```env
DATABASE_URL="file:./dev.db"
```

The SQLite database is stored in `prisma/dev.db`. Generate the Prisma client and apply the existing migrations:

```sh
npx prisma generate
npx prisma migrate deploy
```

For local database changes during development, you can use `npx prisma migrate dev` instead.

### 3. Start the development server

```sh
npm run dev
```

Open `http://localhost:3000` in a browser.

## Available Routes

| Route | Description |
| --- | --- |
| `/` | Lists todo items and allows items to be deleted |
| `/todo` | Displays the form used to create a todo item |

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Remix development server |
| `npm run build` | Create a production build |
| `npm start` | Serve the production build |
| `npm run lint` | Run ESLint |
| `npm run typecheck` | Run the TypeScript type checker |

## Production

Create the production build and start the server:

```sh
npm run build
npm start
```

Before deployment, set `DATABASE_URL` for the target SQLite database and run:

```sh
npx prisma generate
npx prisma migrate deploy
```

## Project Structure

```text
app/
  routes/
    _index.tsx  # Todo list and delete action
    todo.tsx    # Todo creation page and action
  root.tsx      # Root application layout
  styles/       # Tailwind/global styles
prisma/
  migrations/   # Database migrations
  schema.prisma # Prisma data model
public/         # Static assets
```
