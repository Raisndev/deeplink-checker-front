<script setup lang="ts">
import { computed } from 'vue';

const props = defineProps<{
  label?: string;
  disabled?: boolean;
  variant?: 'primary' | 'secondary' | 'outline' | 'tab';
  active?: boolean;
}>();

const emit = defineEmits<{
  click: [];
}>();

const handleClick = () => {
  emit('click');
};

const buttonClasses = computed(() => {
  const base = 'font-medium rounded-lg active:scale-[0.98] transition-all disabled:opacity-50 disabled:cursor-not-allowed';
  
  if (props.variant === 'tab') {
    return props.active 
      ? `${base} flex-1 py-2 text-sm bg-white shadow-sm text-black`
      : `${base} flex-1 py-2 text-sm text-slate-500`;
  }
  
  return `${base} bg-black text-white px-5 py-3`;
});
</script>

<template>
  <button 
    @click="handleClick"
    :disabled="disabled"
    :class="buttonClasses"
  >
    <slot>{{ label }}</slot>
  </button>
</template>
