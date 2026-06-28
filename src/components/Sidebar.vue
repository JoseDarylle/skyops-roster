<template>
  <aside class="sidebar">
    <div class="brand">
      <div class="brand-icon">ST</div>
      <div>
        <h1>SkyOps</h1>
        <p>Hotel Operations</p>
      </div>
    </div>

    <nav class="nav">
      <button
        v-for="item in menu"
        :key="item.key"
        :class="{ active: active === item.key }"
        @click="$emit('change', item.key)"
      >
        <span>{{ item.icon }}</span>
        {{ item.label }}
      </button>
    </nav>

    <div class="user-card">
      <div class="avatar">A</div>
      <div>
        <strong>Admin</strong>
        <small>Sky Tower Housekeeping</small>
      </div>
    </div>
  </aside>
</template>

<script setup>
defineProps({ active: String })
defineEmits(['change'])

const menu = [
  { key: 'roster', label: 'Daily Roster', icon: '📋' },
  { key: 'staff', label: 'Staff Management', icon: '👥' },
  { key: 'reports', label: 'Reports', icon: '📊' },
  { key: 'settings', label: 'Settings', icon: '⚙️' }
]
</script>
