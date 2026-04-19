<template>
  <div class="task-form">
    <h2 class="form-title">Add New Task</h2>

    <div class="form-group">
      <input
        v-model="title"
        type="text"
        placeholder="Task title..."
        class="form-input"
        @keyup.enter="submitTask"
      />
    </div>

    <div class="form-group">
      <textarea
        v-model="description"
        placeholder="Description (optional)..."
        class="form-textarea"
        rows="2"
      ></textarea>
    </div>

    <div class="form-row">
      <select v-model="priority" class="form-select">
        <option value="low">🟢 Low Priority</option>
        <option value="medium">🟡 Medium Priority</option>
        <option value="high">🔴 High Priority</option>
      </select>

      <select v-model="category" class="form-select">
        <option value="general">📋 General</option>
        <option value="work">💼 Work</option>
        <option value="personal">👤 Personal</option>
        <option value="shopping">🛒 Shopping</option>
      </select>
    </div>

    <button @click="submitTask" class="btn-add">
      + Add Task
    </button>

    <p v-if="error" class="error-msg">{{ error }}</p>
  </div>
</template>

<script>
export default {
  name: 'TaskForm',

  // emit an event to the parent (App.vue) when a task is added
  emits: ['add-task'],

  data() {
    return {
      title: '',
      description: '',
      priority: 'medium',
      category: 'general',
      error: ''
    }
  },

  methods: {
    submitTask() {
      // Validation
      if (this.title.trim() === '') {
        this.error = 'Please enter a task title.'
        return
      }

      // Emit the new task to parent
      this.$emit('add-task', {
        id: Date.now(),
        title: this.title.trim(),
        description: this.description.trim(),
        priority: this.priority,
        category: this.category,
        completed: false,
        createdAt: new Date().toLocaleDateString('en-GB')
      })

      // Reset form
      this.title = ''
      this.description = ''
      this.priority = 'medium'
      this.category = 'general'
      this.error = ''
    }
  }
}
</script>

<style scoped>
.task-form {
  background: var(--card-bg);
  border-radius: 16px;
  padding: 24px;
  box-shadow: var(--shadow);
  margin-bottom: 24px;
}

.form-title {
  font-family: var(--font-display);
  font-size: 1.3rem;
  margin-bottom: 16px;
  color: var(--primary);
}

.form-group {
  margin-bottom: 12px;
}

.form-input,
.form-textarea,
.form-select {
  width: 100%;
  padding: 10px 14px;
  border: 2px solid var(--border);
  border-radius: 10px;
  font-size: 0.9rem;
  color: var(--text);
  background: #fff;
  outline: none;
}

.form-input:focus,
.form-textarea:focus,
.form-select:focus {
  border-color: var(--primary);
}

.form-textarea {
  resize: none;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
  margin-bottom: 14px;
}

.btn-add {
  width: 100%;
  padding: 12px;
  background: var(--primary);
  color: white;
  border: none;
  border-radius: 10px;
  font-size: 0.95rem;
  font-weight: 600;
  letter-spacing: 0.5px;
}

.btn-add:hover {
  background: var(--primary-dark);
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(92, 106, 196, 0.3);
}

.error-msg {
  color: var(--danger);
  font-size: 0.85rem;
  margin-top: 8px;
}
</style>
