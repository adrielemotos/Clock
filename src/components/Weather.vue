<template>
    <div class="weather">
        <div v-if="loading">Carregando Clima...</div>

        <div v-else>
            <h2>{{ city }}</h2>
            <p class="temp">{{ temperature }}°C</p>
            <p>{{ description }}</p>
        </div>
    </div>
</template>

<script setup>
import { ref, onMounted } from "vue"

const temperature = ref(null)
const description = ref("")
const city = ref("São Paulo")
const loading = ref(true)

const API_KEY = "6208afbc004d25ad7b14ddeff50efbe0"

async function getWeather() {
    try {
        const response = await fetch(
            `https://api.openweathermap.org/data/2.5/weather?q=${city.value}&appid=${API_KEY}&units=metric&lang=pt_br`
        )

        const data = await response.json()

        temperature.value = Math.round(data.main.temp)
        description.value = data.weather[0].description
    } catch (error) {
        console.error("Erro a buscar clima", error)
    } finally {
        loading.value = false
    }
}

onMounted(() => {
    getWeather()
})
</script>


<style scoped>
.weather {
    background-color: #dd7a343a;
    backdrop-filter: blur(10px);
    padding: 35px;
    border-radius: 20px;
    color: white;
    text-align: center;
    min-width: 380px;
    font-size: 24px;
}

.temp {
    font-size: 2rem;
    font-weight: bold;
}
</style>