# Task Management System

A responsive task management dashboard for organizing work, tracking progress, and keeping project information in one place. The application includes task analytics, notes, resources, and profile preferences with a light/dark theme.

## Features

- Dashboard with total, completed, in-progress, and pending task statistics
- Task list with status filters and title search
- Add, edit, and delete tasks
- Notes workspace with search, creation, and deletion
- Resource library with search, category filtering, and deletion
- Profile information and preference management
- Responsive sidebar navigation
- Light and dark theme support
- Browser-based persistence using `localStorage`

## Tech Stack

- React 19
- TypeScript
- Vite
- React Router
- Tailwind CSS
- Radix UI components
- Recharts
- Lucide React icons

## Getting Started

### Prerequisites

- Node.js 18 or newer
- npm

### Installation

Clone the repository, move into the project directory, and install the dependencies:

```bash
npm install
```

### Development

Start the Vite development server:

```bash
npm run dev
```

Open the local URL printed in the terminal.

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Type-check and create a production build |
| `npm run lint` | Run ESLint |
| `npm run preview` | Preview the production build locally |

## Application Routes

| Route | Description |
| --- | --- |
| `/` | Home page |
| `/dashboard` | Task statistics and overview charts |
| `/tasks` | Search, filter, and manage tasks |
| `/notes` | Search and manage project notes |
| `/resources` | Search and categorize project resources |
| `/profile` | Manage account information and preferences |

## Data Storage

This project does not currently use a backend or authentication service. Data is saved in the browser's `localStorage` and is available again when the app is reopened in the same browser. Clearing site data resets the locally stored tasks, notes, resources, and profile information.

## Project Structure

```text
src/
├── components/    Reusable UI and feature components
├── context/       Notes and resources state management
├── data/          Initial task data
├── hooks/         Theme and local-storage hooks
├── pages/         Home, notes, resources, and profile views
├── Providers/     Task state provider
├── routing/       React Router configuration
├── shared/        Shared navigation, cards, dialogs, and controls
└── styles/        Task status styling configuration
```

## Production Build

Create an optimized build with:

```bash
npm run build
```

The generated files are placed in `dist/` and can be served by any static hosting provider.
