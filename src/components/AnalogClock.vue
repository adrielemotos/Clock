<template>
    <div class="clock">
        <div v-for="n in 12" :key="n" class="number" :style="{ transform: `rotate(${n * 30}deg)` }">
            <span :style="{ transform: `rotate(-${n * 30}deg)` }">
                {{ n }}
            </span>
        </div>
    </div>

    <div class="hand hour" :style="{ transform: `rotate(${hourAngle}deg)` }"></div>
    <div class="hand minute" :style="{ transform: `rotate(${minuteAngle}deg)` }"></div>
    <div class="hand second" :style="{ transform: `rotate(${secondAngle}deg)` }"></div>
</template>

<script setup>
import { ref, onMounted } from 'vue';

const hourAngle = ref(0);
const minuteAngle = ref(0);
const secondAngle = ref(0);

function updateClock() {
    const now = new Date();
    hourAngle.value = (now.getHours() % 12) * 30 + now.getMinutes() * 0.5;
    minuteAngle.value = now.getMinutes() * 6;
    secondAngle.value = now.getSeconds() * 6;
}

onMounted(() => {
    setInterval(updateClock, 1000);
    updateClock();
});

function getNumberStyle(n) {
    const angle = (n * 30 - 90) * (Math.PI / 180); // converte para radianos
    const radius = 100; // ajuste conforme o tamanho do relógio
    const x = radius * Math.cos(angle);
    const y = radius * Math.sin(angle);
    return {
        position: 'absolute',
        top: `${50 + y}px`,
        left: `${50 + x}px`,
        transform: 'translate(-50%, -50%)'
    };
}
</script>

<style>
.clock {
    position: relative;
    width: 250px;
    height: 250px;
    border: 5px solid #ffffff8f;
    border-radius: 50%;
    margin: 50px auto;
    background: #6e5738d2;
}

.number {
    color: #ffffff;
    font-weight: bold;
    font-size: 16px;
    position: absolute;
    width: 100%;
    height: 100%;
    transform-origin: center;
    text-align: center;
    
}

.number span {

    display: inline-block;
    margin-top: 15px;
    font-weight: bold;
}

.hand {
    position: absolute;
    width: 50%;
    height: 2px;
    background: rgb(255, 255, 255);
    top: 50%;
    left: 50%;
    transform-origin: 0% 50%;
}

.hand.hour {
    height: 3px;
    width: 56px;
    background-color: #46331a;
}

.hand.minute {
    height: 3px;
    width: 76px;
}

.hand.second {
    height: 1px;
    width: 76px;
}
</style>