<template>
  <label class="field">
    {{ label }}

    <select
      :value="modelValue"
      :disabled="disabled"
      @change="$emit('update:modelValue', $event.target.value)"
    >
      <option value="">Select staff</option>

      <option
        v-for="name in staffNames"
        :key="name"
        :value="name"
      >
        {{ name }}
      </option>
    </select>
  </label>
</template>

<script setup>
defineProps({
  label: String,
  modelValue: String,
  staffNames: Array,
  disabled: {
    type: Boolean,
    default: false
  }
})

defineEmits(['update:modelValue'])
</script>