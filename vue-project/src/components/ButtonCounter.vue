<template>
<p> Hey {{name}} </p>
<p> your phone number is {{ phnum }}</p>
<p> Your email is {{ email }}</p>



</template>

<script setup>
import { defineProps} from 'vue';
const props = defineProps({
    name: String , email : String, phnum :Number
});

// import { defineProps } from 'vue';
// const props = defineProps ( "phnum");
</script>

<!--  name: {
    type: String,
    required: true
},
phnum: {
    type: Number,
    required: true
},
email: {
    type: String,
    required: true -->