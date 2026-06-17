<script setup>
import { ref } from 'vue';

const gasolineGallons = ref();
const gasolinePrice = ref(3.312);
const gasolinePay = ref();
const gasolineMoney = ref();
const gasolineMoney2 = ref();
const gasolineGallons2 = ref();
function calculateGasoline() {
    if (!gasolineMoney.value) {
        alert("Please, enter the value of the Extra gasoline you wish to purchase");
        return;
    }
    
    gasolinePay.value = gasolineMoney.value / gasolinePrice.value;
}

function calculateMoney() {
    if (!gasolineGallons2.value) {
        alert("Please, enter the gallons of gasoline to calculate the money");
        return;
    }
    
    gasolineMoney2.value = gasolineGallons2.value * gasolinePrice.value;
}
</script>
<style>
#center{
    text-align: center;
    position: fixed;
    top: 20px;
    left: 20px;
} 
h4 {
    color: #BCB88A;
    background-color: #2d2a2a;
    border-radius: 16px;
    border: 3px solid #bcbc74;
    padding: 20px 40px;
    margin: 20px auto;
    width: fit-content;
    text-align: center;
    font-family: system-ui, -apple-system, sans-serif;
}

h6 {
    color: #BCB88A;
    background-color: #2d2a2a;
    border-radius: 16px;
    border: 3px solid #bcbc74;
    padding: 20px 40px;
    margin: 20px auto;
    width: fit-content;
    text-align: center;
    font-family: system-ui, -apple-system, sans-serif;
}


body{
    background-color: blanchedalmond;
    padding-bottom: 80px; 
}

#gasoline {
background-color: rgba(212, 199, 183, 0.007);
color: rgb(38, 38, 38);
font-weight: bold;
padding-inline: 10px;
}

#gasoline::placeholder{
    color: rgba(38, 38, 38, 0.384);
    font-weight: bold;
    font-family: system-ui, -apple-system, sans-serif;

}

button{
    color: #BCB88A;
    background-color: #2d2a2a;
    margin: 20px auto;
    font-family: system-ui, -apple-system, sans-serif;
}

p{
    color: rgb(38, 38, 38);
    font-family: system-ui, -apple-system, sans-serif;
    text-align: center;
}
div{
    background-color: rgba(212, 199, 183, 0.37);
    border-radius: 10px;
    border: 2px solid #252522;
    padding: 20px 40px;
    margin: 20px auto;
    text-align: center;
    font-family: system-ui, -apple-system, sans-serif;
}

footer {
    background-color: #2d2a2a;
    color: #BCB88A;
    padding: 15px;
    width: 100%;
    border-top: 3px solid #bcbc74;
    position: fixed;
    bottom: 0;
    left: 0;

}

#footer {

    color: inherit;
    font-family: system-ui, -apple-system, sans-serif;
}

#priceCard {
    position: fixed;
    top: 20px;
    right: 20px;
    background-color: #2d2a2a;
    color: #BCB88A;
    border-radius: 8px;
    border: 2px solid #bcbc74;
    padding: 10px 15px;
    margin: 0;
    z-index: 1000;
    display: flex;
    align-items: center;
    gap: 10px;
    width: auto;
}

#galonValue {
    background-color: transparent;
    color: #BCB88A;
    border: 1px solid #bcbc74;
    border-radius: 4px;
    padding: 5px;
    font-size: 12px;
    width: 60px;
    font-family: system-ui, -apple-system, sans-serif;
}
</style>
<template>
    <div id="priceCard">
        <label for="galonValue">Price per gallon:</label>
        <input id="galonValue" type="number" placeholder="3.312 $" v-model="gasolinePrice" />
    </div>
    <h4>Ing. Duck's Gasoline Calculator</h4>
    
    <h6>Gasoline Calculator</h6>
    <div>
        <p>Enter the value of the Extra gasoline you wish to purchase:</p>
        <input id="gasoline" type="number" placeholder="Enter the value of the Extra gasoline" v-model="gasolineMoney"/>
        <button @click="calculateGasoline">Calculate</button>
        <p>The amount of gallons of gasoline you will receive is: {{ gasolinePay }} Gallons</p>
    </div>
    <h6>Money Calculator</h6>
    <div>
        <p> Enter the gallons of gasoline to calculate the money:</p>
        <input id="gasoline" type="number" placeholder="Enter the gallons of gasoline" v-model="gasolineGallons2"/>
        <button @click="calculateMoney">Calculate</button>
        <p>The amount of money you will receive is: {{ gasolineMoney2 }} $</p>
    </div>
    
<footer>
<p id="footer">
    Thank you for using Ing. Duck's Gasoline Calculator :)
</p>
</footer>
</template>