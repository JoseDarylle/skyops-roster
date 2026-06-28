<template>
  <section class="panel no-print">
    <PanelTitle title="Reports" subtitle="Daily summary for current roster." />

    <div class="report-grid">
      <div class="report-card">
        <span>Date</span>
        <strong>{{ rosterDate }}</strong>
      </div>
      <div class="report-card">
        <span>Staff Count</span>
        <strong>{{ staffList.length }}</strong>
      </div>
      <div class="report-card">
        <span>Maxim Assigned</span>
        <strong>{{ maxims.filter(Boolean).length }}/25</strong>
      </div>
      <div class="report-card">
        <span>Duties Assigned</span>
        <strong>{{ Object.values(duties).filter(Boolean).length }}/6</strong>
      </div>
    </div>
  </section>
</template>

<script setup>
import PanelTitle from './PanelTitle.vue'

defineProps({
  rosterDate: String,
  staffList: Array,
  maxims: Array,
  supervisors: Array,
  duties: Object
})
</script>
