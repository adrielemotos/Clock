<template>
  <div class="background">
    <div class="overlay">
      <div class="main">
        <div class="container">
          <div class="app">
            <AnalogClock />
            <Weather />
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import AnalogClock from './components/AnalogClock.vue'
import Weather from './components/Weather.vue'
</script>

<style>
html,
body #app {
  margin: 0;
  height: 100%;
}

body {
  font-family: "Playfair Display", serif;
}

.app {
  display: flex;
  align-items: center;
  gap: 320px;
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
  align-items: flex-start;
  padding-top: 140px;
}

.main {
  gap: 60px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.container {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 60px;
}
</style>