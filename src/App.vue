<template>
  <div class="min-h-screen bg-gradient-to-br from-sky-500 to-indigo-600 text-white flex flex-col items-center px-4 py-10">
    <!-- 標題 -->
    <h1 class="text-3xl md:text-5xl font-bold mb-8 text-center">
      🌤️ 即時天氣查詢
    </h1>

    <!-- 查詢輸入區 -->
    <div class="w-full max-w-md flex flex-col sm:flex-row gap-4 mb-8">
      <input
        v-model="city"
        type="text"
        placeholder="輸入城市名稱（例：Taipei）"
        class="flex-1 px-4 py-3 rounded-xl text-gray-800 text-lg focus:outline-none"
        @keyup.enter="getWeatherByCity"
      />
      <button
        @click="getWeatherByCity"
        class="bg-yellow-400 hover:bg-yellow-500 text-gray-800 font-semibold rounded-xl px-6 py-3 transition duration-200"
      >
        查詢
      </button>
    </div>

    <!-- 自動定位按鈕 -->
    <button
      @click="getWeatherByLocation"
      class="mb-10 bg-green-400 hover:bg-green-500 text-gray-800 font-semibold rounded-xl px-6 py-3 transition duration-200"
    >
      📍 使用我的定位查詢
    </button>

    <!-- 結果卡片 -->
    <div
      v-if="weather"
      class="bg-white/20 backdrop-blur-lg rounded-2xl p-8 w-full max-w-lg text-center shadow-xl"
    >
      <h2 class="text-3xl font-bold mb-4">{{ weather.name }}</h2>
      <p class="text-5xl font-extrabold mb-2">{{ weather.main.temp.toFixed(1) }}°C</p>
      <p class="text-xl capitalize mb-4">{{ weather.weather[0].description }}</p>
      <div class="grid grid-cols-2 gap-4 text-lg">
        <div>💨 風速：{{ weather.wind.speed }} m/s</div>
        <div>💧 濕度：{{ weather.main.humidity }}%</div>
      </div>
    </div>

    <!-- 載入中 / 錯誤訊息 -->
    <div v-if="loading" class="text-lg mt-6 animate-pulse">讀取中...</div>
    <div v-if="error" class="text-lg mt-6 text-red-200">{{ error }}</div>
  </div>
</template>

<script setup>
import { ref } from "vue";

const API_KEY = "3fb29ad6bc6c15480ca9665346a64dc1"; // ← 改成你自己的 OpenWeatherMap API key
const city = ref("");
const weather = ref(null);
const loading = ref(false);
const error = ref("");

const getWeatherByCity = async () => {
  if (!city.value) {
    error.value = "請輸入城市名稱";
    return;
  }
  await fetchWeather(`https://api.openweathermap.org/data/2.5/weather?q=${city.value}&appid=${API_KEY}&units=metric&lang=zh_tw`);
};

const getWeatherByLocation = () => {
  if (!navigator.geolocation) {
    error.value = "此瀏覽器不支援定位功能";
    return;
  }
  loading.value = true;
  navigator.geolocation.getCurrentPosition(
    async (pos) => {
      const { latitude, longitude } = pos.coords;
      await fetchWeather(`https://api.openweathermap.org/data/2.5/weather?lat=${latitude}&lon=${longitude}&appid=${API_KEY}&units=metric&lang=zh_tw`);
    },
    () => {
      loading.value = false;
      error.value = "定位失敗，請允許定位權限";
    }
  );
};

const fetchWeather = async (url) => {
  try {
    loading.value = true;
    error.value = "";
    const res = await fetch(url);
    if (!res.ok) throw new Error("查無資料，請確認城市名稱是否正確");
    weather.value = await res.json();
  } catch (err) {
    error.value = err.message;
  } finally {
    loading.value = false;
  }
};
</script>

<style>
body {
  margin: 0;
  font-family: "Noto Sans TC", sans-serif;
}
</style>
