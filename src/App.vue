<template>
  <LoginPage
    v-if="checkingSession === false && !user"
    @logged-in="handleLoggedIn"
  />

  <div v-else-if="checkingSession" class="loading-screen">
    Loading SkyOps...
  </div>

  <div v-else class="app-shell">
    <Sidebar :active="activePage" @change="changePage" />

    <main class="main">
      <div class="logout-row no-print">
        <span>Logged in as: {{ user.email }} | Role: {{ role }}</span>
        <button class="logout-btn" @click="logout">Logout</button>
      </div>

      <Topbar
        :active-page="activePage"
        :roster-date="rosterDate"
        @date-change="handleDateChange"
        @print="printRoster"
        @refresh="refreshAll"
      />

      <Dashboard
        :staff-list="staffList"
        :maxims="maxims"
        :supervisors="supervisors"
        :duties="duties"
        :loading="loading"
      />

      <section v-if="errorMessage" class="alert error">
        {{ errorMessage }}
      </section>

      <DailyRoster
        v-if="activePage === 'roster'"
        :staff-list="staffList"
        :can-edit="canEditRoster"
        v-model:maxims="maxims"
        v-model:supervisors="supervisors"
        v-model:duties="duties"
        v-model:notes="notes"
        @save="saveRoster"
      />

      <StaffManager
        v-if="activePage === 'staff' && role === 'admin'"
        :staff-list="staffList"
        @refresh="refreshAll"
      />

      <ReportsPanel
        v-if="activePage === 'reports'"
        :roster-date="rosterDate"
        :staff-list="staffList"
        :maxims="maxims"
        :supervisors="supervisors"
        :duties="duties"
      />

      <SettingsPanel v-if="activePage === 'settings' && role === 'admin'" />

      <section
        v-if="(activePage === 'staff' || activePage === 'settings') && role !== 'admin'"
        class="alert error"
      >
        You do not have permission to access this page.
      </section>

      <RosterPreview
        class="print-only print-area"
        :roster-date="rosterDate"
        :maxims="maxims"
        :supervisors="supervisors"
        :duties="duties"
        :notes="notes"
      />
    </main>
  </div>
</template>

<script setup>
import { computed, onMounted, ref, watch } from 'vue'
import { supabase } from './services/supabase'

import LoginPage from './components/LoginPage.vue'
import Sidebar from './components/Sidebar.vue'
import Topbar from './components/Topbar.vue'
import Dashboard from './components/Dashboard.vue'
import DailyRoster from './components/DailyRoster.vue'
import StaffManager from './components/StaffManager.vue'
import ReportsPanel from './components/ReportsPanel.vue'
import SettingsPanel from './components/SettingsPanel.vue'
import RosterPreview from './components/RosterPreview.vue'

const today = new Date().toISOString().split('T')[0]

const checkingSession = ref(true)
const user = ref(null)
const role = ref('guest')

const activePage = ref('roster')
const rosterDate = ref(localStorage.getItem('skyops_v2_date') || today)
const staffList = ref([])

const maxims = ref(Array(25).fill(''))
const supervisors = ref(Array(4).fill(''))
const duties = ref({
  amHouseman: '',
  pmHouseman: '',
  b1Duties: '',
  allRounder: '',
  roomPrep: '',
  specialTask: ''
})
const notes = ref('')

const loading = ref(false)
const errorMessage = ref('')

const canEditRoster = computed(() => {
  return role.value === 'admin' || role.value === 'supervisor'
})

const assignmentRows = computed(() => {
  const rows = []

  maxims.value.forEach((name, index) => {
    rows.push({
      roster_date: rosterDate.value,
      assignment_type: 'maxim',
      assignment_no: index + 1,
      staff_name: name || null,
      notes: null
    })
  })

  Object.entries(duties.value).forEach(([key, value]) => {
    rows.push({
      roster_date: rosterDate.value,
      assignment_type: key,
      assignment_no: null,
      staff_name: value || null,
      notes: null
    })
  })

  if (notes.value.trim()) {
    rows.push({
      roster_date: rosterDate.value,
      assignment_type: 'notes',
      assignment_no: null,
      staff_name: null,
      notes: notes.value.trim()
    })
  }

  return rows
})

onMounted(async () => {
  const { data } = await supabase.auth.getSession()
  user.value = data.session?.user || null

  if (user.value) {
    await loadRole()
    await refreshAll()
  }

  checkingSession.value = false

  supabase.auth.onAuthStateChange(async (_event, session) => {
    user.value = session?.user || null

    if (user.value) {
      await loadRole()
      await refreshAll()
    } else {
      role.value = 'guest'
    }
  })
})

watch(rosterDate, value => {
  localStorage.setItem('skyops_v2_date', value)
})

async function loadRole() {
  role.value = 'guest'

  if (!user.value) return

  const { data, error } = await supabase
    .from('profiles')
    .select('role')
    .eq('id', user.value.id)
    .single()

  if (!error && data?.role) {
    role.value = data.role
  }
}

function changePage(page) {
  if ((page === 'staff' || page === 'settings') && role.value !== 'admin') {
    activePage.value = 'roster'
    return
  }

  activePage.value = page
}

async function handleLoggedIn() {
  const { data } = await supabase.auth.getSession()
  user.value = data.session?.user || null

  if (user.value) {
    await loadRole()
    await refreshAll()
  }
}

async function logout() {
  await supabase.auth.signOut()
  user.value = null
  role.value = 'guest'
  activePage.value = 'roster'
  staffList.value = []
  maxims.value = Array(25).fill('')
  supervisors.value = Array(4).fill('')
  notes.value = ''
}

async function refreshAll() {
  await loadStaff()
  await loadRoster()
}

async function handleDateChange(value) {
  rosterDate.value = value
  await loadRoster()
}

async function loadStaff() {
  loading.value = true
  errorMessage.value = ''

  const { data, error } = await supabase
    .from('staff')
    .select('*')
    .eq('active', true)
    .order('created_at', { ascending: true })

  if (error) {
    errorMessage.value = 'Staff load error: ' + error.message
    staffList.value = []
  } else {
    staffList.value = data || []
  }

  loading.value = false
}

async function loadRoster() {
  loading.value = true
  errorMessage.value = ''

  maxims.value = Array(25).fill('')
  supervisors.value = Array(4).fill('')
  duties.value = {
    amHouseman: '',
    pmHouseman: '',
    b1Duties: '',
    allRounder: '',
    roomPrep: '',
    specialTask: ''
  }
  notes.value = ''

  const { data: rosterRows, error: rosterError } = await supabase
    .from('daily_rosters')
    .select('*')
    .eq('roster_date', rosterDate.value)

  const { data: supervisorRows, error: supervisorError } = await supabase
    .from('supervisors')
    .select('*')
    .eq('roster_date', rosterDate.value)
    .order('slot_no', { ascending: true })

  if (rosterError || supervisorError) {
    errorMessage.value = 'Roster load error: ' + (rosterError?.message || supervisorError?.message)
    loading.value = false
    return
  }

  ;(rosterRows || []).forEach(row => {
    if (row.assignment_type === 'maxim' && row.assignment_no) {
      maxims.value[row.assignment_no - 1] = row.staff_name || ''
    }

    if (row.assignment_type in duties.value) {
      duties.value[row.assignment_type] = row.staff_name || ''
    }

    if (row.assignment_type === 'notes') {
      notes.value = row.notes || ''
    }
  })

  ;(supervisorRows || []).forEach(row => {
    supervisors.value[row.slot_no - 1] = row.staff_name || ''
  })

  loading.value = false
}

async function saveRoster() {
  if (!canEditRoster.value) {
    errorMessage.value = 'You do not have permission to save roster.'
    return
  }

  loading.value = true
  errorMessage.value = ''

  await supabase.from('daily_rosters').delete().eq('roster_date', rosterDate.value)
  await supabase.from('supervisors').delete().eq('roster_date', rosterDate.value)

  const supervisorRows = supervisors.value.map((name, index) => ({
    roster_date: rosterDate.value,
    slot_no: index + 1,
    staff_name: name || null
  }))

  const { error: rosterError } = await supabase
    .from('daily_rosters')
    .insert(assignmentRows.value)

  const { error: supervisorError } = await supabase
    .from('supervisors')
    .insert(supervisorRows)

  if (rosterError || supervisorError) {
    errorMessage.value = 'Save error: ' + (rosterError?.message || supervisorError?.message)
  } else {
    alert('Roster saved to Supabase.')
  }

  loading.value = false
}

function printRoster() {
  window.print()
}
</script>