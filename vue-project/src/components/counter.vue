<template>
<p> The counter is {{ counter }}</p>    
<button @click="counter++"> increase</button>
<button @click="counter--">decrease</button>
<slot></slot>
<h2> {{ counter>0? "positive number":"Negative number" }}</h2>
</template>

<script setup>
// import { defineProps} from 'vue';
// const props = defineProps(["counter"]);
import { ref } from 'vue';
let counter =ref(0)


</script>
<style scoped>
p{
background-color: bisque;
color: black;
padding: 5px;
border-radius: 5px; 
display: flex ;
align-items: center;
}
button{
    margin: 10px;
    padding: 5px;
    background-color: rgb(107, 86, 126);
    color: black;
    border: none;
}

</style>
