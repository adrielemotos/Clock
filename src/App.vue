<template>
  <div class="background">
    <div class="overlay">
      <div class="leaves">
        <span v-for="n in 15" :key="n" :style="randomLeafStyle()">
          🍂🍁
        </span>
      </div>
      <div class="main">

        <div class="container">

          <div class="app">
            <div class="top-section">
              <AnalogClock />
              <Weather />
            </div>
          </div>

          <MusicPlayer />

        </div>

      </div>
    </div>
  </div>
</template>

<script setup>
import AnalogClock from './components/AnalogClock.vue'
import MusicPlayer from './components/MusicPlayer.vue';
import Weather from './components/Weather.vue'

function randomLeafStyle() {
  const left = Math.random() * 100
  const duration = 10 + Math.random() * 10
  const size = 1 + Math.random() * 1.5
  const delay = Math.random() * 5

  return {
    left: left + '%',
    animationDuration: duration + 's',
    fontSize: size + 'rem',
    animationDelay: delay + 's'
  }
}
</script>

<style>
html,
body,
#app {
  margin: 0;
  height: 100%;
}

body {
  font-family: "Playfair Display", serif;
}

.background {
  position: fixed;
  inset: 0;
  background-image: url('./assets/catimage.jpg');
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
}

.overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(rgba(60, 42, 33, 0.7),
      rgba(92, 64, 51, 0.4));
  display: flex;
  justify-content: center;
  align-items: flex-start;
  padding-top: 120px;
}

.main {
  width: 100%;
  display: flex;
  justify-content: center;
}

.container {
  width: 100%;
  max-width: 1200px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 300px;
  padding: 0 20px;
}

.app {
  display: flex;
  justify-content: center;
  width: 100%;
}

.top-section {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: clamp(40px, 8vw, 160px);
  flex-wrap: wrap;
}

@media (max-width: 900px) {

  .top-section {
    flex-direction: column;
    gap: 60px;
  }

  .container {
    gap: 70px;
  }

}

.leaves {
  position: absolute;
  inset: 0;
  pointer-events: none;
  overflow: hidden;
  z-index: 0;
}

.leaves span {
  position: absolute;
  top: -10%;
  opacity: 0.7;
  animation: fall linear infinite;
}

@keyframes fall {
  0% {
    transform: translate(0, 0) rotate(0deg);
  }

  50% {
    transform: translate(30px, 50vh) rotate(180deg);
  }

  100% {
    transform: translate(-30px, 110vh) rotate(360deg);
  }
}
</style>