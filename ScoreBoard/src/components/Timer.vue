<template>
  <h3>⏱️ {{ formattedTime }}</h3>
</template>

<script setup>
import { computed } from 'vue';

const props = defineProps({ time: Number });

const formattedTime = computed(() => {
  const min = Math.floor(props.time / 60).toString().padStart(2, '0');
  const sec = (props.time % 60).toString().padStart(2, '0');
  return `${min}:${sec}`;
});
</script>