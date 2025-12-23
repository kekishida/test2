# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Simple TODO application built with React and Vite. Users can add, complete, and delete TODO items.

## Development Commands

```bash
# Install dependencies
npm install

# Start development server (runs on http://localhost:5173)
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

## Technology Stack

- **React 18**: UI library
- **Vite**: Build tool and dev server
- **Vanilla CSS**: Styling (no CSS frameworks)

## Architecture

- `index.html`: Entry HTML file
- `src/main.jsx`: React application entry point
- `src/App.jsx`: Main TODO component with state management
- `src/App.css`: Component-specific styles
- `src/index.css`: Global styles

## Component Structure

### App Component (`src/App.jsx`)

The main component manages the entire TODO application state using React hooks:

- **State Management**: Uses `useState` for todos list and input field
- **Todo Object Structure**: `{ id: number, text: string, completed: boolean }`
- **Key Functions**:
  - `addTodo()`: Adds new todo item
  - `toggleTodo(id)`: Toggles completion status
  - `deleteTodo(id)`: Removes todo item
  - `handleKeyPress()`: Handles Enter key to add todo

## Styling Approach

- Modern gradient background
- Card-based container design
- Hover effects for better UX
- Responsive design with flexbox
