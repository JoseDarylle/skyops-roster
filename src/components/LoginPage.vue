<template>
  <div class="login-container">
    <div class="login-card">
      <h1>SkyOps Admin</h1>
      <p>Please sign in to continue.</p>

      <form @submit.prevent="login">
        <input
          v-model="email"
          type="email"
          placeholder="Email"
          required
        />

        <input
          v-model="password"
          type="password"
          placeholder="Password"
          required
        />

        <button :disabled="loading">
          {{ loading ? 'Signing in...' : 'Login' }}
        </button>

        <p v-if="error" class="error">{{ error }}</p>
      </form>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { supabase } from '../services/supabase'

const emit = defineEmits(['logged-in'])

const email = ref('')
const password = ref('')
const loading = ref(false)
const error = ref('')

async function login() {
  loading.value = true
  error.value = ''

  const { error: loginError } = await supabase.auth.signInWithPassword({
    email: email.value,
    password: password.value
  })

  if (loginError) {
    error.value = loginError.message
  } else {
    emit('logged-in')
  }

  loading.value = false
}
</script>

<style scoped>
.login-container{
  display:flex;
  justify-content:center;
  align-items:center;
  height:100vh;
  background:#f4f6fb;
}

.login-card{
  width:380px;
  background:white;
  padding:30px;
  border-radius:16px;
  box-shadow:0 10px 30px rgba(0,0,0,.15);
}

h1{
  margin-bottom:8px;
}

p{
  color:#666;
}

input{
  width:100%;
  padding:12px;
  margin-top:15px;
  border:1px solid #ddd;
  border-radius:8px;
  box-sizing:border-box;
}

button{
  width:100%;
  margin-top:20px;
  padding:12px;
  border:none;
  background:#12345b;
  color:white;
  border-radius:8px;
  cursor:pointer;
  font-size:16px;
}

button:hover{
  background:#0d2745;
}

.error{
  margin-top:15px;
  color:red;
}
</style>