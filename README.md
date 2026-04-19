# TaskFlow – Task Manager App

A responsive task management application built with Vue.js 3. This project was built to practice Vue.js fundamentals including components, props, emits, computed properties, and localStorage.

---

## Features

- **Add Tasks** – Create tasks with title, description, priority, and category
- **Complete Tasks** – Mark tasks as done with a single click
- **Delete Tasks** – Remove individual tasks or clear all completed at once
- **Filter Tasks** – Filter by status (All / Active / Completed) or priority (High / Medium / Low)
- **Search** – Search tasks by title or description in real time
- **Category Filter** – Filter by General, Work, Personal, or Shopping
- **Stats Overview** – See total, active, completed, and high-priority counts
- **Persistent Storage** – Tasks are saved in localStorage and remain after page refresh

---

## Vue.js Concepts Used

| Concept | Where Used |
|---------|-----------|
| `components` | App broken into 5 reusable components |
| `props` | Passing tasks data to TaskList, TaskItem, StatsBar |
| `emits` | Child components communicate with parent via events |
| `v-model` | Two-way binding on form inputs |
| `v-for` | Rendering task lists and filter buttons |
| `v-if / v-show` | Conditional rendering (empty state, error message) |
| `computed` | filteredTasks, stats counts |
| `methods` | addTask, toggleTask, deleteTask, clearCompleted |
| `localStorage` | Persisting tasks between sessions |

---

## Tech Stack

- **Vue.js 3** (Options API)
- **Vite** (build tool)
- **CSS3** (scoped styles per component)
- **localStorage** (no backend needed)

---

## Project Structure

```
task-manager/
├── index.html
├── package.json
├── vite.config.js
└── src/
    ├── main.js
    ├── App.vue              # Root component – manages all state
    ├── assets/
    │   └── style.css        # Global CSS variables and base styles
    └── components/
        ├── StatsBar.vue     # Displays task statistics
        ├── TaskForm.vue     # Form to add new tasks
        ├── TaskFilter.vue   # Search and filter controls
        ├── TaskList.vue     # Renders the list of TaskItem components
        └── TaskItem.vue     # Individual task card
```

---

## Installation & Setup

### Requirements
- Node.js 16+
- npm

### Steps

```bash
# 1. Clone the repository
git clone https://github.com/your-username/task-manager.git
cd task-manager

# 2. Install dependencies
npm install

# 3. Run development server
npm run dev

# 4. Open in browser
# http://localhost:5173
```

---

## Author

**Saba Alhalabi**  
Frontend Web Developer  
Vue.js · JavaScript · HTML · CSS
