<!-- <template>
<form @submit.prevent="handleSubmit">
    <div>
    <label for="name">Name:</label>
    <input 
        id="name" 
        v-model="name" 
        @blur="validateName"
    />
    <span v-if="errors.name" style="color:red">{{ errors.name }}</span>
    </div>

    <div>
    <label for="email">Email:</label>
    <input 
        id="email" 
        v-model="email" 
        @blur="validateEmail"
    />
    <span v-if="errors.email" style="color:red">{{ errors.email }}</span>
    </div>

    <button type="submit">Submit</button>
</form>
</template>

<script>
export default {
    name: "MyForm",
    data() {
return {
        name: "",
        email: "",
        errors: {}
    };
},
methods: {
validateName() {
    if (!this.name) {
        this.errors.name = "Name is required";
    } else {
        this.errors.name = "";
    }
},
validateEmail() {
    const pattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    if (!this.email) {
        this.errors.email = "Email is required";
    } else if (!pattern.test(this.email)) {
        this.errors.email = "Invalid email format";
    } else {
        this.errors.email = "";
    }
    },
handleSubmit() {
    this.validateName();
    this.validateEmail();

    if (!this.errors.name && !this.errors.email) {
        alert("Form submitted successfully!");
    }
    }
}
};
</script> -->




<template>
<div>
    <h2>{{ message }}</h2>
</div>
</template>

<script>
export default {
    name: "MyForm",
    props: {
        message: String
    }
}
</script>
