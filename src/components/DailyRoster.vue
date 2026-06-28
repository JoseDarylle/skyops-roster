<template>
  <section class="panel no-print">
    <PanelTitle title="Maxim Assignment 1 - 25" subtitle="Select staff from Supabase staff list." />

    <p v-if="!canEdit" class="view-only-note">
      View-only mode. You can view the roster but cannot edit or save changes.
    </p>

    <div class="maxim-grid">
      <div v-for="num in 25" :key="num" class="maxim-card">
        <strong>Maxim {{ num }}</strong>
        <select v-model="maxims[num - 1]" :disabled="!canEdit">
          <option value="">Select staff</option>
          <option v-for="staff in staffNames" :key="staff" :value="staff">{{ staff }}</option>
        </select>
      </div>
    </div>
  </section>

  <section class="two-columns no-print">
    <section class="panel">
      <PanelTitle title="Supervisors" subtitle="Up to 4 supervisor slots." />

      <label v-for="num in 4" :key="num" class="field">
        Supervisor {{ num }}
        <select v-model="supervisors[num - 1]" :disabled="!canEdit">
          <option value="">Select supervisor</option>
          <option v-for="staff in staffNames" :key="staff" :value="staff">{{ staff }}</option>
        </select>
      </label>
    </section>

    <section class="panel">
      <PanelTitle title="Duties" subtitle="Daily operational roles." />

      <div class="duty-grid">
        <DutyField label="AM Houseman" v-model="duties.amHouseman" :staff-names="staffNames" :disabled="!canEdit" />
        <DutyField label="PM Houseman" v-model="duties.pmHouseman" :staff-names="staffNames" :disabled="!canEdit" />
        <DutyField label="B1 Duties" v-model="duties.b1Duties" :staff-names="staffNames" :disabled="!canEdit" />
        <DutyField label="All Rounder" v-model="duties.allRounder" :staff-names="staffNames" :disabled="!canEdit" />
        <DutyField label="Room Prep" v-model="duties.roomPrep" :staff-names="staffNames" :disabled="!canEdit" />
        <DutyField label="Special Task" v-model="duties.specialTask" :staff-names="staffNames" :disabled="!canEdit" />
      </div>
    </section>
  </section>

  <section class="panel no-print">
    <PanelTitle title="Notes / Reminders" subtitle="Optional notes for shift handover." />

    <textarea
      v-model="notes"
      :disabled="!canEdit"
      placeholder="VIP arrival, rollaway bed, linen run, late checkout..."
    ></textarea>

    <div v-if="canEdit" class="save-row">
      <button class="btn primary" @click="$emit('save')">Save Roster to Supabase</button>
    </div>
  </section>
</template>

<script setup>
import { computed } from 'vue'
import PanelTitle from './PanelTitle.vue'
import DutyField from './DutyField.vue'

const maxims = defineModel('maxims', { type: Array, required: true })
const supervisors = defineModel('supervisors', { type: Array, required: true })
const duties = defineModel('duties', { type: Object, required: true })
const notes = defineModel('notes', { type: String, required: true })

const props = defineProps({
  staffList: {
    type: Array,
    required: true
  },
  canEdit: {
    type: Boolean,
    default: false
  }
})

defineEmits(['save'])

const staffNames = computed(() => props.staffList.map(staff => staff.name))
</script>