<template>
  <div :class="['task-item', { completed: task.completed }]">

    <!-- Checkbox -->
    <button
      :class="['check-btn', { done: task.completed }]"
      @click="$emit('toggle', task.id)"
      :title="task.completed ? 'Mark as active' : 'Mark as completed'"
    >
      <span v-if="task.completed">✓</span>
    </button>

    <!-- Task Content -->
    <div class="task-content">
      <div class="task-header">
        <h4 class="task-title">{{ task.title }}</h4>
        <div class="task-badges">
          <span :class="['badge-priority', task.priority]">
            {{ priorityLabel }}
          </span>
          <span class="badge-category">{{ categoryLabel }}</span>
        </div>
      </div>
      <p v-if="task.description" class="task-desc">{{ task.description }}</p>
      <p class="task-date">Added: {{ task.createdAt }}</p>
    </div>

    <!-- Delete Button -->
    <button class="delete-btn" @click="$emit('delete', task.id)" title="Delete task">
      ✕
    </button>

  </div>
</template>

<script>
export default {
  name: 'TaskItem',

  // props received from parent (TaskList or App.vue)
  props: {
    task: {
      type: Object,
      required: true
    }
  },

  emits: ['toggle', 'delete'],

  computed: {
    priorityLabel() {
      const labels = { high: '🔴 High', medium: '🟡 Medium', low: '🟢 Low' }
      return labels[this.task.priority] || 'Medium'
    },

    categoryLabel() {
      const labels = {
        general: '📋 General',
        work: '💼 Work',
        personal: '👤 Personal',
        shopping: '🛒 Shopping'
      }
      return labels[this.task.category] || '📋 General'
    }
  }
}
</script>

<style scoped>
.task-item {
  background: var(--card-bg);
  border-radius: 14px;
  padding: 16px 18px;
  display: flex;
  align-items: flex-start;
  gap: 14px;
  box-shadow: 0 2px 10px rgba(0,0,0,0.06);
  border-left: 4px solid var(--primary);
  margin-bottom: 12px;
  animation: slideIn 0.3s ease;
}

@keyframes slideIn {
  from { opacity: 0; transform: translateY(-8px); }
  to   { opacity: 1; transform: translateY(0); }
}

.task-item.completed {
  opacity: 0.6;
  border-left-color: var(--success);
}

.check-btn {
  width: 26px;
  height: 26px;
  min-width: 26px;
  border-radius: 50%;
  border: 2px solid var(--primary);
  background: white;
  font-size: 0.85rem;
  color: white;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-top: 2px;
}

.check-btn.done {
  background: var(--success);
  border-color: var(--success);
}

.check-btn:hover {
  transform: scale(1.1);
}

.task-content {
  flex: 1;
}

.task-header {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 6px;
  margin-bottom: 4px;
}

.task-title {
  font-size: 0.95rem;
  font-weight: 600;
}

.task-item.completed .task-title {
  text-decoration: line-through;
  color: var(--text-muted);
}

.task-badges {
  display: flex;
  gap: 6px;
  flex-wrap: wrap;
}

.badge-priority,
.badge-category {
  font-size: 0.72rem;
  padding: 3px 10px;
  border-radius: 20px;
  font-weight: 500;
}

.badge-priority.high   { background: #fde8e8; color: #c0392b; }
.badge-priority.medium { background: #fef9e7; color: #b7770d; }
.badge-priority.low    { background: #e8f8f0; color: #1e8449; }

.badge-category {
  background: #eef0ff;
  color: var(--primary);
}

.task-desc {
  font-size: 0.85rem;
  color: var(--text-muted);
  margin-top: 4px;
}

.task-date {
  font-size: 0.78rem;
  color: var(--text-muted);
  margin-top: 6px;
}

.delete-btn {
  background: none;
  border: none;
  color: var(--text-muted);
  font-size: 0.9rem;
  padding: 4px 8px;
  border-radius: 6px;
  line-height: 1;
}

.delete-btn:hover {
  background: #fde8e8;
  color: var(--danger);
}
</style>
