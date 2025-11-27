<script setup>
import {ref} from 'vue';
const currDate = ref(new Date().toLocaleDateString());
</script>

<template>
<div>
  <h1>{{ currDate }}</h1>
</div>
</template>

<style scoped>
</style>