<template>
  <section class="panel no-print">
    <div class="panel-header"><div><h3>Maxim Assignment 1 - 25</h3><p>Select staff names from the dropdown.</p></div></div>
    <div class="maxim-grid">
      <div v-for="num in 25" :key="num" class="maxim-card">
        <strong>Maxim {{ num }}</strong>
        <select v-model="maxims[num - 1]">
          <option value="">Select staff</option>
          <option v-for="staff in staffList" :key="staff" :value="staff">{{ staff }}</option>
        </select>
      </div>
    </div>
  </section>

  <section class="two-column no-print">
    <div class="panel">
      <div class="panel-header"><div><h3>Supervisors</h3><p>Use up to 4 supervisors.</p></div></div>
      <label v-for="num in 4" :key="num" class="field-label">
        Supervisor {{ num }}
        <select v-model="supervisors[num - 1]">
          <option value="">Select supervisor</option>
          <option v-for="staff in staffList" :key="staff" :value="staff">{{ staff }}</option>
        </select>
      </label>
    </div>

    <div class="panel">
      <div class="panel-header"><div><h3>Duties</h3><p>Houseman and special daily assignment.</p></div></div>
      <div class="duty-grid">
        <DutySelect label="AM Houseman" v-model="duties.amHouseman" :staff-list="staffList" />
        <DutySelect label="PM Houseman" v-model="duties.pmHouseman" :staff-list="staffList" />
        <DutySelect label="B1 Duties" v-model="duties.b1Duties" :staff-list="staffList" />
        <DutySelect label="All Rounder" v-model="duties.allRounder" :staff-list="staffList" />
        <DutySelect label="Room Prep" v-model="duties.roomPrep" :staff-list="staffList" />
        <DutySelect label="Special Task" v-model="duties.specialTask" :staff-list="staffList" />
      </div>
    </div>
  </section>

  <section class="panel no-print">
    <div class="panel-header"><div><h3>Notes / Reminders</h3><p>Optional notes for the shift.</p></div></div>
    <textarea v-model="notes" placeholder="Example: VIP arrival, rollaway bed request, linen run, late checkout..."></textarea>
  </section>
</template>
<script setup>
import DutySelect from './DutySelect.vue'
const maxims = defineModel('maxims', { type: Array, required: true })
const supervisors = defineModel('supervisors', { type: Array, required: true })
const duties = defineModel('duties', { type: Object, required: true })
const notes = defineModel('notes', { type: String, required: true })
defineProps({ staffList: { type: Array, required: true } })
</script>
