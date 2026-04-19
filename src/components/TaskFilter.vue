<template>
  <div class="task-filter">

    <!-- Search -->
    <input
      v-model="searchText"
      type="text"
      placeholder="🔍 Search tasks..."
      class="search-input"
      @input="emitFilters"
    />

    <!-- Filter Buttons -->
    <div class="filter-buttons">
      <button
        v-for="btn in filterOptions"
        :key="btn.value"
        :class="['filter-btn', { active: activeFilter === btn.value }]"
        @click="setFilter(btn.value)"
      >
        {{ btn.label }}
      </button>
    </div>

    <!-- Category Filter -->
    <select v-model="activeCategory" class="category-select" @change="emitFilters">
      <option value="all">All Categories</option>
      <option value="general">📋 General</option>
      <option value="work">💼 Work</option>
      <option value="personal">👤 Personal</option>
      <option value="shopping">🛒 Shopping</option>
    </select>

  </div>
</template>

<script>
export default {
  name: 'TaskFilter',

  emits: ['filter-change'],

  data() {
    return {
      searchText: '',
      activeFilter: 'all',
      activeCategory: 'all',
      filterOptions: [
        { label: 'All',       value: 'all' },
        { label: 'Active',    value: 'active' },
        { label: 'Completed', value: 'completed' },
        { label: '🔴 High',   value: 'high' },
        { label: '🟡 Medium', value: 'medium' },
        { label: '🟢 Low',    value: 'low' },
      ]
    }
  },

  methods: {
    setFilter(value) {
      this.activeFilter = value
      this.emitFilters()
    },

    emitFilters() {
      this.$emit('filter-change', {
        search: this.searchText,
        status: this.activeFilter,
        category: this.activeCategory
      })
    }
  }
}
</script>

<style scoped>
.task-filter {
  background: var(--card-bg);
  border-radius: 16px;
  padding: 20px 24px;
  box-shadow: var(--shadow);
  margin-bottom: 20px;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.search-input {
  padding: 10px 14px;
  border: 2px solid var(--border);
  border-radius: 10px;
  font-size: 0.9rem;
  outline: none;
  width: 100%;
}

.search-input:focus {
  border-color: var(--primary);
}

.filter-buttons {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.filter-btn {
  padding: 6px 14px;
  border: 2px solid var(--border);
  border-radius: 20px;
  background: white;
  font-size: 0.82rem;
  font-weight: 500;
  color: var(--text);
}

.filter-btn:hover,
.filter-btn.active {
  background: var(--primary);
  border-color: var(--primary);
  color: white;
}

.category-select {
  padding: 8px 14px;
  border: 2px solid var(--border);
  border-radius: 10px;
  font-size: 0.88rem;
  outline: none;
  background: white;
  color: var(--text);
}

.category-select:focus {
  border-color: var(--primary);
}
</style>
