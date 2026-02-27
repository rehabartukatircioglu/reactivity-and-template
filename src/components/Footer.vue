<script setup>
import { ref } from "vue";
const year = ref("2025");
</script>

<template>
  <footer>
    Learn more about me at
    <a target="_blank" href="https://vuejs.org">Vue.js</a>
  </footer>
</template>

<style scoped>
footer {
  margin-top: 35px;
  font-size: 0.8rem;
}

a {
  color: #40b883;
}
</style>
