<template>
    <div class="clock">

        <div v-for="n in 12" :key="n" class="number" :style="{ transform: `rotate(${n * 30}deg)` }">
            <span :style="{ transform: `rotate(-${n * 30}deg)` }">
                {{ n }}
            </span>
        </div>

        <div class="hand hour" :style="{ transform: `rotate(${hourAngle}deg)` }"></div>
        <div class="hand minute" :style="{ transform: `rotate(${minuteAngle}deg)` }"></div>
        <div class="hand second" :style="{ transform: `rotate(${secondAngle}deg)` }"></div>

        <div class="center-wrapper">
            <div class="center-leaf">🍁</div>
        </div>

    </div>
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
    margin: 0 20px;
    background: #6e5738d2;
    overflow: hidden;
    box-shadow:
        0 0 0 10px rgba(139, 94, 60, 0.6),
        0 10px 30px rgba(0, 0, 0, 0.3);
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
    bottom: 50%;
    left: 50%;
    transform-origin: bottom center;
    transform: translateX(-50%);
}

.hand.hour {
    width: 6px;
    height: 60px;
    background-color: #dd7a34;
    border-radius: 10px;
}

.hand.minute {
    width: 4px;
    height: 80px;
    background: white;
    border-radius: 10px;
}

.hand.second {
    width: 2px;
    height: 100px;
    background-color: #eb3373c2;
    border-radius: 10px;
}

.center-wrapper {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(5%, -0%);
    z-index: 10;
}

.center-leaf {
    font-size: 26px;
    filter: drop-shadow(0 0 3px rgba(0, 0, 0, 0.4));
    animation: sway 3s ease-in-out infinite;
}

@keyframes sway {
    0% {
        transform: translate(-50%, -50%) rotate(-10deg);
    }

    50% {
        transform: translate(-50%, -50%) rotate(10deg);
    }

    100% {
        transform: translate(-50%, -50%) rotate(-10deg);
    }
}
</style>