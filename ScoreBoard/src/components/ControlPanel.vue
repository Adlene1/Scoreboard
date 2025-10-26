<template>
  <div>
    <button @click="$emit('goalBarca')">+1 Barcelona</button>
    <button @click="$emit('goalMadrid')">+1 Madrid</button>
    <br /><br />
    <button @click="$emit('start')">Start Match</button>
    <button @click="$emit('stop')">Stop Match</button>
  </div>
</template>