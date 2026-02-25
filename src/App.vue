<template>
  <div class="background">
    <div class="overlay">
      <div class="app">
        <AnalogClock />
      </div>
    </div>
  </div>
</template>

<script setup>
import AnalogClock from './components/AnalogClock.vue'
</script>

<style>
html,
body #app {
  margin: 0;
  height: 100%;
}

.background {
  position: fixed;
  top: 0;
  left: 0;
  height: 100vh;
  width: 100vw;
  background-image: url('./assets/catimage.jpg');
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
}

.overlay {
  background: linear-gradient(rgba(60, 42, 33, 0.7),
      rgba(92, 64, 51, 0.4));
  position: absolute;
  top: 0;
  left: 0;
  height: 100%;
  width: 100%;
  display: flex;
  justify-content: center;
  align-items: center;
}
</style>