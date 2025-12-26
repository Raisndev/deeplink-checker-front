<script setup lang="ts">
defineProps<{
  modelValue?: string;
  placeholder?: string;
  type?: string;
}>();

const emit = defineEmits<{
  'update:modelValue': [value: string];
}>();

const handleInput = (event: Event) => {
  const target = event.target as HTMLInputElement;
  emit('update:modelValue', target.value);
};
</script>

<template>
  <input 
    :value="modelValue"
    @input="handleInput"
    :type="type || 'text'" 
    :placeholder="placeholder" 
    class=" px-4 py-3 border border-slate-200 rounded-lg focus:ring-2 focus:ring-black outline-none transition-all mb-0"
  />
</template>
