<template>
  <header class="app-header">
    <div><p class="eyebrow">Operations Board</p><h2>Daily Roster Planner</h2><p class="subtitle">Maxim 1-25, supervisors, houseman, room prep and special task.</p></div>
    <div class="header-actions">
      <input type="date" :value="rosterDate" @input="$emit('update-date', $event.target.value)">
      <button class="btn primary" @click="$emit('print')">Print / PDF</button>
      <button class="btn danger" @click="$emit('clear')">Clear</button>
    </div>
  </header>
</template>
<script setup>
defineProps({ rosterDate: { type: String, required: true } })
defineEmits(['update-date', 'print', 'clear'])
</script>
