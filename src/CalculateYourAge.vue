<style>
body{
    background-color: beige;
}

#center{
    text-align: center;
    color: rgb(245, 243, 243);
    border-color: black;
    border-radius: 10px;
    border-width: 50px;
    border-style: solid;
    padding: 10px;
    margin: 10px;
    background-color: black;
    padding-inline: 15px;
    padding-block: 10px;
    border-radius: 10px;
}

button{
    background-color: rgb(152, 200, 84);
}

#dateborn{
    background-color: rgb(255, 255, 253);
    color: black;
}

h3{
    color: rgb(27, 25, 25);
    font-weight: bold;
}

p{
    color: rgb(27, 25, 25);
    font-weight: bold;
}

</style>

<script setup lang="ts">
import { ref } from 'vue';

const dateborn = ref();
const finalAge = ref();

function calculateAge() {
    if (!dateborn.value) {
        alert("Ingrese una fecha de nacimiento");
        return;
    }
    
    // Parse the date as local time to avoid timezone offset issues
    const [yearStr, monthStr, dayStr] = dateborn.value.split('-');
    const dateBornFinal = new Date(parseInt(yearStr, 10), parseInt(monthStr, 10) - 1, parseInt(dayStr, 10));
    
    const today = new Date();

    if (dateBornFinal > today) {
        alert("Ingrese una fecha de nacimiento válida");
        return;
    }

    let year = today.getFullYear() - dateBornFinal.getFullYear();
    const month = today.getMonth() - dateBornFinal.getMonth();
    const day = today.getDate() - dateBornFinal.getDate();

    if (month < 0 || (month === 0 && day < 0)) {
        year--;
    }

    finalAge.value = year;
}


</script>

<template>
    <div>
        <h1 id="center">CALCULADORA DE EDAD</h1>
        <h3>Ingrese su fecha de nacimiento</h3>
        <input id="dateborn" type="date" placeholder="Ingresa tu fecha de nacimiento" v-model="dateborn"/>
        <button @click="calculateAge">Calcular</button>
        <p>La edad es : {{ finalAge }}</p>
    </div>
</template>