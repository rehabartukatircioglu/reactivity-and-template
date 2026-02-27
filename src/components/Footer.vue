<script setup>
import { ref } from "vue";
const href = ref("https://vuejs.org");
const year = ref("2025");
</script>

<template>
  <!--v-bind:href yerine :href yazılabilir. :href="href" olduğu için de :href olarak kalabilir -->
  <footer>
    <p>
      Learn more about me at
      <a target="_blank" :href="'https://vuejs.org'">vuejs.org</a>
    </p>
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
