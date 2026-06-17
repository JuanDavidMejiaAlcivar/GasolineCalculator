<script setup>
import { ref } from 'vue';

const message = ref("");

const count = ref(0);
function imcrement() {
    count.value++;
}
function decrement() {
    count.value--;
}
function onInput(e) {
    message.value = e.target.value;
}
function reset(){
    count.value = 0;
}
</script>

<template>
    <div id="center">
        <h1>{{ message }}</h1>
        <p>Escribe algo:</p>
        <input @input="onInput" placeholder="Escribe algo" />
        <p>Contador:</p>
        <button @click="imcrement">Sumar</button>
        <button @click="decrement">Restar</button>
        <p>El contador es: {{ count }}</p>
        <button @click="reset">Reset</button>
    </div>
</template>