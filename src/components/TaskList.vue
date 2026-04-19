<template>
  <div class="task-list">

    <!-- Empty State -->
    <div v-if="tasks.length === 0" class="empty-state">
      <p class="empty-icon">📭</p>
      <p class="empty-text">No tasks found.</p>
      <p class="empty-sub">Try a different filter or add a new task!</p>
    </div>

    <!-- Task Items -->
    <TaskItem
      v-for="task in tasks"
      :key="task.id"
      :task="task"
      @toggle="$emit('toggle', $event)"
      @delete="$emit('delete', $event)"
    />

  </div>
</template>

<script>
import TaskItem from './TaskItem.vue'

export default {
  name: 'TaskList',

  components: {
    TaskItem
  },

  props: {
    tasks: {
      type: Array,
      required: true
    }
  },

  emits: ['toggle', 'delete']
}
</script>

<style scoped>
.task-list {
  min-height: 100px;
}

.empty-state {
  text-align: center;
  padding: 40px 20px;
  background: var(--card-bg);
  border-radius: 16px;
  box-shadow: var(--shadow);
}

.empty-icon {
  font-size: 3rem;
  margin-bottom: 10px;
}

.empty-text {
  font-size: 1.1rem;
  font-weight: 600;
  color: var(--text);
}

.empty-sub {
  font-size: 0.88rem;
  color: var(--text-muted);
  margin-top: 4px;
}
</style>
