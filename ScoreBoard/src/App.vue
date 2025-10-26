<template>
  <div class="container">
    <ScoreBoard :barcaScore="barca" :madridScore="madrid" />

    <Timer :time="time" />

    <ControlPanel
      @goalBarca="barca++"
      @goalMadrid="madrid++"
      @start="startMatch"
      @stop="stopMatch"
    />
  </div>
</template>

<script setup>
import { ref } from 'vue';
import ScoreBoard from './components/ScoreBoard.vue';
import Timer from './components/Timer.vue';
import ControlPanel from './components/ControlPanel.vue';

const barca = ref(0);
const madrid = ref(0);
const time = ref(0);
let interval = null;

const startMatch = () => {
  if (!interval) {
    interval = setInterval(() => time.value++, 1000);
  }
};

const stopMatch = () => {
  clearInterval(interval);
  interval = null;
};
</script>

<style>
.container {
  width: 400px;
  margin: 50px auto;
  text-align: center;
  font-family: Arial, sans-serif;
}
button {
  margin: 5px;
  padding: 10px 15px;
  cursor: pointer;
}
</style>