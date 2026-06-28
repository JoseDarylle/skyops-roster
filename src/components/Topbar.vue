<template>
  <header class="topbar">
    <div>
      <p class="eyebrow">Sky Tower</p>
      <h2>{{ pageTitle }}</h2>
      <p class="subtitle">Professional housekeeping roster management system.</p>
    </div>

    <div class="topbar-actions">
      <input type="date" :value="rosterDate" @input="$emit('date-change', $event.target.value)">
      <button class="btn ghost" @click="$emit('refresh')">Refresh</button>
      <button class="btn gold" @click="$emit('print')">Print / PDF</button>
    </div>
  </header>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  activePage: String,
  rosterDate: String
})

defineEmits(['date-change', 'print', 'refresh'])

const pageTitle = computed(() => {
  if (props.activePage === 'staff') return 'Staff Management'
  if (props.activePage === 'reports') return 'Reports'
  if (props.activePage === 'settings') return 'Settings'
  return 'Daily Roster Planner'
})
</script>
