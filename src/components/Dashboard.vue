<template>
  <section class="stats no-print">
    <div class="stat">
      <span>Total Staff</span>
      <strong>{{ staffList.length }}</strong>
    </div>
    <div class="stat">
      <span>Maxim Assigned</span>
      <strong>{{ assigned }}/25</strong>
    </div>
    <div class="stat">
      <span>Supervisors</span>
      <strong>{{ supervisorCount }}/4</strong>
    </div>
    <div class="stat gold-card">
      <span>Status</span>
      <strong>{{ loading ? 'Loading' : 'Cloud Ready' }}</strong>
    </div>
  </section>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  staffList: Array,
  maxims: Array,
  supervisors: Array,
  duties: Object,
  loading: Boolean
})

const assigned = computed(() => props.maxims.filter(Boolean).length)
const supervisorCount = computed(() => props.supervisors.filter(Boolean).length)
</script>
