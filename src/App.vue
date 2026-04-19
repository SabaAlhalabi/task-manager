<template>
  <div class="app">

    <!-- Header -->
    <header class="app-header">
      <div class="header-inner">
        <div class="logo">
          <span class="logo-icon">✦</span>
          <span class="logo-text">TaskFlow</span>
        </div>
        <p class="header-sub">Stay organized, stay productive</p>
      </div>
    </header>

    <!-- Main Content -->
    <main class="app-main">
      <div class="container">

        <!-- Stats -->
        <StatsBar :tasks="tasks" />

        <div class="layout">

          <!-- Left: Form -->
          <div class="left-col">
            <TaskForm @add-task="addTask" />
          </div>

          <!-- Right: Filter + List -->
          <div class="right-col">
            <TaskFilter @filter-change="updateFilters" />

            <!-- Results count -->
            <p class="results-count">
              Showing <strong>{{ filteredTasks.length }}</strong> of {{ tasks.length }} tasks
            </p>

            <TaskList
              :tasks="filteredTasks"
              @toggle="toggleTask"
              @delete="deleteTask"
            />

            <!-- Clear completed button -->
            <button
              v-if="completedCount > 0"
              class="btn-clear"
              @click="clearCompleted"
            >
              🗑 Clear {{ completedCount }} completed task{{ completedCount > 1 ? 's' : '' }}
            </button>

          </div>
        </div>
      </div>
    </main>

    <!-- Footer -->
    <footer class="app-footer">
      <p>TaskFlow © 2023 · Built by Saba Alhalabi · Vue.js 3</p>
    </footer>

  </div>
</template>

<script>
import StatsBar   from './components/StatsBar.vue'
import TaskForm   from './components/TaskForm.vue'
import TaskFilter from './components/TaskFilter.vue'
import TaskList   from './components/TaskList.vue'

export default {
  name: 'App',

  components: {
    StatsBar,
    TaskForm,
    TaskFilter,
    TaskList
  },

  data() {
    return {
      // Load tasks from localStorage, or use default sample tasks
      tasks: JSON.parse(localStorage.getItem('taskflow-tasks')) || [
        {
          id: 1,
          title: 'Review Vue.js documentation',
          description: 'Read about components, props, and emits.',
          priority: 'high',
          category: 'work',
          completed: false,
          createdAt: '01/01/2023'
        },
        {
          id: 2,
          title: 'Buy groceries',
          description: 'Milk, eggs, bread, and vegetables.',
          priority: 'medium',
          category: 'shopping',
          completed: true,
          createdAt: '01/01/2023'
        },
        {
          id: 3,
          title: 'Go for a morning walk',
          description: '',
          priority: 'low',
          category: 'personal',
          completed: false,
          createdAt: '02/01/2023'
        }
      ],

      // Active filters
      filters: {
        search: '',
        status: 'all',
        category: 'all'
      }
    }
  },

  computed: {
    // Filter tasks based on search, status, and category
    filteredTasks() {
      return this.tasks.filter(task => {

        // Search filter
        const matchSearch = task.title.toLowerCase().includes(this.filters.search.toLowerCase()) ||
                            task.description.toLowerCase().includes(this.filters.search.toLowerCase())

        // Status filter
        let matchStatus = true
        if (this.filters.status === 'active')    matchStatus = !task.completed
        if (this.filters.status === 'completed') matchStatus = task.completed
        if (this.filters.status === 'high')      matchStatus = task.priority === 'high'
        if (this.filters.status === 'medium')    matchStatus = task.priority === 'medium'
        if (this.filters.status === 'low')       matchStatus = task.priority === 'low'

        // Category filter
        const matchCategory = this.filters.category === 'all' || task.category === this.filters.category

        return matchSearch && matchStatus && matchCategory
      })
    },

    completedCount() {
      return this.tasks.filter(t => t.completed).length
    }
  },

  methods: {
    addTask(newTask) {
      this.tasks.unshift(newTask) // add to beginning of list
      this.saveTasks()
    },

    toggleTask(id) {
      const task = this.tasks.find(t => t.id === id)
      if (task) {
        task.completed = !task.completed
        this.saveTasks()
      }
    },

    deleteTask(id) {
      this.tasks = this.tasks.filter(t => t.id !== id)
      this.saveTasks()
    },

    clearCompleted() {
      this.tasks = this.tasks.filter(t => !t.completed)
      this.saveTasks()
    },

    updateFilters(newFilters) {
      this.filters = newFilters
    },

    // Save to localStorage so tasks persist on page refresh
    saveTasks() {
      localStorage.setItem('taskflow-tasks', JSON.stringify(this.tasks))
    }
  }
}
</script>

<style scoped>
.app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

/* Header */
.app-header {
  background: linear-gradient(135deg, #5c6ac4, #4a58b5);
  color: white;
  padding: 28px 0 24px;
  text-align: center;
}

.logo {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  margin-bottom: 6px;
}

.logo-icon {
  font-size: 1.8rem;
  color: var(--accent);
}

.logo-text {
  font-family: var(--font-display);
  font-size: 2rem;
  font-weight: 700;
  letter-spacing: 1px;
}

.header-sub {
  opacity: 0.8;
  font-size: 0.9rem;
  letter-spacing: 0.5px;
}

/* Main */
.app-main {
  flex: 1;
  padding: 32px 16px;
}

.container {
  max-width: 1100px;
  margin: 0 auto;
}

.layout {
  display: grid;
  grid-template-columns: 340px 1fr;
  gap: 24px;
  align-items: start;
}

.results-count {
  font-size: 0.85rem;
  color: var(--text-muted);
  margin-bottom: 12px;
}

.btn-clear {
  width: 100%;
  padding: 10px;
  margin-top: 16px;
  background: #fde8e8;
  color: var(--danger);
  border: none;
  border-radius: 10px;
  font-size: 0.88rem;
  font-weight: 500;
}

.btn-clear:hover {
  background: #fad4d4;
}

/* Footer */
.app-footer {
  background: #2d3748;
  color: #a0aec0;
  text-align: center;
  padding: 16px;
  font-size: 0.82rem;
}

/* Responsive */
@media (max-width: 768px) {
  .layout {
    grid-template-columns: 1fr;
  }
}
</style>
