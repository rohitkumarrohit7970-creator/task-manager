# Task Manager Application

A simple Task Manager application with a frontend built in React (Vite) and a backend built in Node.js (Express), interacting via a REST API.

## Features

- **Frontend**:
  - React (via Vite)
  - Display list of tasks
  - Add new tasks
  - Mark tasks as complete/incomplete
  - Delete tasks
  - Filter tasks by status (All, Active, Completed)
  - Edit existing task titles directly inline (double-click the title or click "Edit")
  - Simple, clean CSS structure
  - Graceful handling of loading states and errors

- **Backend**:
  - Node.js & Express
  - RESTful API endpoints (`GET`, `POST`, `PATCH`, `DELETE`)
  - Basic input validation
  - Persistent storage using a local `tasks.json` file. Data persists across reloads and restarts.

## Prerequisites
- Node.js (v14 or newer recommended)
- npm or yarn

## Setup and Run Instructions

This project is separated into two directories: `backend` and `frontend`. You will need to run both simultaneously in two different terminal windows.

### 1. Backend Setup

Open your first terminal window and navigate to the `backend` folder:

```bash
cd backend
npm install
npm start
```
*(If `npm start` is not defined, use `node server.js`)*

The backend server will run on `http://localhost:3001`. Data is saved in `backend/data/tasks.json`.

### 2. Frontend Setup

Open your second terminal window and navigate to the `frontend` folder:

```bash
cd frontend
npm install
npm run dev
```

The frontend server will typically run on `http://localhost:5173`. Open this URL in your browser to view and interact with the Task Manager.

## Assignment Overview

This solution covers all core requirements:
- React for component structure, state handling, and API integration.
- Node.js/Express for API design, routing, validation, and JSON responses.
- An intentionally small footprint prioritizing clean separation of concerns and correctness.

**Bonus Items Implemented:**
- Filter tasks by status (All, Active, Completed).
- Edit an existing task title (Inline editing logic in `TaskItem`).
- Persist tasks (Saved safely in the `tasks.json` file on the backend).