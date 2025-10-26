<template>
  <h2>🏆 Barcelona {{ barcaScore }} - {{ madridScore }} Real Madrid</h2>
</template>

<script setup>
defineProps({
  barcaScore: Number,
  madridScore: Number
});
</script>