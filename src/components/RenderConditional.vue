<script setup>
import { ref } from 'vue';

const awesome = ref(true);

function toggle(){
    awesome.value = !awesome.value;
}

</script>

<template>
<button @click="toggle">Cambiar</button>
<h1 v-if="awesome">Vue es genial :3</h1>
<h1 v-else>Vaya, que mal.</h1>
</template>