<template>
  <section class="panel preview-panel">
    <div class="preview-header">
      <h3>SkyOps Daily Roster</h3>
      <p>{{ formattedDate }}</p>
    </div>

    <div class="preview-grid">
      <div class="preview-box">
        <h4>Supervisors</h4>
        <ol>
          <li v-for="(name, index) in supervisors" :key="index">{{ name || '-' }}</li>
        </ol>
      </div>

      <div class="preview-box">
        <h4>Duties</h4>
        <p><strong>AM Houseman:</strong> {{ duties.amHouseman || '-' }}</p>
        <p><strong>PM Houseman:</strong> {{ duties.pmHouseman || '-' }}</p>
        <p><strong>B1 Duties:</strong> {{ duties.b1Duties || '-' }}</p>
        <p><strong>All Rounder:</strong> {{ duties.allRounder || '-' }}</p>
        <p><strong>Room Prep:</strong> {{ duties.roomPrep || '-' }}</p>
        <p><strong>Special Task:</strong> {{ duties.specialTask || '-' }}</p>
      </div>
    </div>

    <div class="preview-box">
      <h4>Maxim Assignment</h4>
      <div class="preview-maxims">
        <p v-for="(name, index) in maxims" :key="index">
          <strong>Maxim {{ index + 1 }}:</strong> {{ name || '-' }}
        </p>
      </div>
    </div>

    <div class="preview-box">
      <h4>Notes</h4>
      <p>{{ notes || '-' }}</p>
    </div>
  </section>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  rosterDate: String,
  maxims: Array,
  supervisors: Array,
  duties: Object,
  notes: String
})

const formattedDate = computed(() => {
  if (!props.rosterDate) return '-'
  return new Date(props.rosterDate + 'T00:00:00').toLocaleDateString('en-AU', {
    weekday: 'long',
    day: '2-digit',
    month: 'long',
    year: 'numeric'
  })
})
</script>
