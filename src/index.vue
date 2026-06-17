<script setup>
import { ref } from 'vue';
import CalculateGasoline from './CalculateGasoline.vue';
import TasksList from './TasksList.vue';

const currentView = ref('menu');

function gasolineCalculator(){
    currentView.value = 'gasoline';
}
function listOfTasks(){
    currentView.value = 'tasks';
}
function backToMenu(){
    currentView.value = 'menu';
}
</script>
<template>
  <div v-if="currentView === 'menu'">
    <h4>List of proyects</h4>
    <button @click="gasolineCalculator">GASOLINE CALCULATOR</button>
    <button @click="listOfTasks">LIST OF TASKS</button>
  </div>
  
  <div v-else-if="currentView === 'gasoline'">
    <button @click="backToMenu" style="margin-bottom: 20px;">⬅ Back to Menu</button>
    <CalculateGasoline />
  </div>
  
  <div v-else-if="currentView === 'tasks'">
    <button @click="backToMenu" style="margin-bottom: 20px;">⬅ Back to Menu</button>
    <TasksList />
  </div>
</template>