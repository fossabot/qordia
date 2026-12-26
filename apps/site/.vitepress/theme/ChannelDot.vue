<script setup lang="ts">
defineProps<{ channel: number }>();
</script>

<template>
  <!-- A channel as Qordia shows it before a window's title: a dot in its colour, with its number. -->
  <span class="dot" :data-channel="channel">{{ channel }}</span>
</template>

<style scoped>
.dot {
  display: inline-grid;
  flex: none;
  place-items: center;
  width: var(--size, 20px);
  height: var(--size, 20px);
  border-radius: 50%;
  background: var(--channel);
  color: #000;
  font: 700 calc(var(--size, 20px) * 0.62) / 1 var(--sans);
}
</style>
