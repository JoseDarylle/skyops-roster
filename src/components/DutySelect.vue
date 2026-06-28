<template>
  <label class="field-label">
    {{ label }}
    <select :value="modelValue" @change="$emit('update:modelValue', $event.target.value)">
      <option value="">Select staff</option>
      <option v-for="staff in staffList" :key="staff" :value="staff">{{ staff }}</option>
    </select>
  </label>
</template>
<script setup>
defineProps({ label: { type: String, required: true }, modelValue: { type: String, default: '' }, staffList: { type: Array, required: true } })
defineEmits(['update:modelValue'])
</script>
