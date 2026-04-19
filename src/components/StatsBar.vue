<template>
  <div class="stats-bar">
    <div class="stat-card">
      <span class="stat-number">{{ total }}</span>
      <span class="stat-label">Total</span>
    </div>
    <div class="stat-card active">
      <span class="stat-number">{{ active }}</span>
      <span class="stat-label">Active</span>
    </div>
    <div class="stat-card done">
      <span class="stat-number">{{ completed }}</span>
      <span class="stat-label">Completed</span>
    </div>
    <div class="stat-card high">
      <span class="stat-number">{{ highPriority }}</span>
      <span class="stat-label">High Priority</span>
    </div>
  </div>
</template>

<script>
export default {
  name: 'StatsBar',

  props: {
    tasks: {
      type: Array,
      required: true
    }
  },

  // computed properties — automatically recalculate when tasks change
  computed: {
    total() {
      return this.tasks.length
    },
    active() {
      return this.tasks.filter(t => !t.completed).length
    },
    completed() {
      return this.tasks.filter(t => t.completed).length
    },
    highPriority() {
      return this.tasks.filter(t => t.priority === 'high' && !t.completed).length
    }
  }
}
</script>

<style scoped>
.stats-bar {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 14px;
  margin-bottom: 24px;
}

.stat-card {
  background: var(--card-bg);
  border-radius: 14px;
  padding: 18px 14px;
  text-align: center;
  box-shadow: var(--shadow);
  border-top: 4px solid var(--primary);
}

.stat-card.active { border-top-color: var(--accent); }
.stat-card.done   { border-top-color: var(--success); }
.stat-card.high   { border-top-color: var(--danger); }

.stat-number {
  display: block;
  font-size: 1.8rem;
  font-weight: 700;
  font-family: var(--font-display);
  color: var(--text);
}

.stat-label {
  display: block;
  font-size: 0.78rem;
  color: var(--text-muted);
  text-transform: uppercase;
  letter-spacing: 1px;
  margin-top: 4px;
}

@media (max-width: 500px) {
  .stats-bar { grid-template-columns: repeat(2, 1fr); }
}
</style>
