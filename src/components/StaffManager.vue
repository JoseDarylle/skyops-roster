<template>
  <section class="panel no-print">
    <PanelTitle title="Staff Management" subtitle="Add staff to Supabase and use them in roster dropdowns." />

    <form class="staff-form" @submit.prevent="addStaff">
      <input v-model="newName" placeholder="Enter staff name">
      <select v-model="newRole">
        <option>Staff</option>
        <option>Supervisor</option>
        <option>Houseman</option>
      </select>
      <button class="btn primary" :disabled="loading">{{ loading ? 'Saving...' : 'Add Staff' }}</button>
    </form>

    <p v-if="message" class="message">{{ message }}</p>

    <div class="staff-grid">
      <div v-for="staff in staffList" :key="staff.id" class="staff-card">
        <div class="avatar">{{ staff.name.charAt(0).toUpperCase() }}</div>
        <div>
          <strong>{{ staff.name }}</strong>
          <small>{{ staff.role || 'Staff' }}</small>
        </div>
        <button class="btn small danger" @click="deleteStaff(staff.id)">Delete</button>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'
import { supabase } from '../services/supabase'
import PanelTitle from './PanelTitle.vue'

defineProps({
  staffList: {
    type: Array,
    required: true
  }
})

const emit = defineEmits(['refresh'])

const newName = ref('')
const newRole = ref('Staff')
const loading = ref(false)
const message = ref('')

async function addStaff() {
  const name = newName.value.trim()
  if (!name) {
    message.value = 'Please enter a staff name.'
    return
  }

  loading.value = true
  message.value = ''

  const { error } = await supabase
    .from('staff')
    .insert([{ name, role: newRole.value, active: true }])

  if (error) {
    message.value = error.message
  } else {
    message.value = 'Staff added successfully.'
    newName.value = ''
    newRole.value = 'Staff'
    emit('refresh')
  }

  loading.value = false
}

async function deleteStaff(id) {
  if (!confirm('Delete this staff?')) return

  loading.value = true
  message.value = ''

  const { error } = await supabase
    .from('staff')
    .delete()
    .eq('id', id)

  if (error) {
    message.value = error.message
  } else {
    message.value = 'Staff deleted.'
    emit('refresh')
  }

  loading.value = false
}
</script>
