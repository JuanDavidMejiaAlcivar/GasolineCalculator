<script setup>
import { ref } from 'vue';

const tasks = ref([]);
const task = ref('');

const addTask = () => {
    if (task.value.trim() !== '') {
        tasks.value.push({
            id: Date.now(),
            name: task.value.trim(),
            isCompleted: false
        });
        task.value = '';
    }
}
const removeTask = (id) => {
    tasks.value = tasks.value.filter(task => task.id !== id);
}

</script>
<style>
#center{
    text-align: center;
    position: fixed;
    top: 20px;
    left: 20px;
} 
h1 {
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

ul {
    list-style-type: none;
    padding: 0;
}

#tasksList{
    color: rgb(38, 38, 38);
    font-family: system-ui, -apple-system, sans-serif;
    text-align: center;
}
</style>
<template>
    <h4>List of Tasks</h4>
    <input v-model="task" id="addTask" type="text" placeholder="Task">
    <button @click="addTask">Add Task</button>
    <ul>
        <li v-for="task in tasks" :key="task.id" id="tasksList" >
            {{ task.name }} <button @click.stop="removeTask(task.id)">Remove</button>
        </li>
    </ul>
</template>


