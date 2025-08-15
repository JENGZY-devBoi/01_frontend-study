<script setup lang="ts">
const signupForm = reactive({
    username: '',
    firstname: '',
    lastname: '',
    password: ''
});

const onSumbitSignup = async () => {
    const signupData = {
        username: signupForm.username,
        password: signupForm.password,
        firstname: signupForm.firstname,
        lastname: signupForm.lastname
    };

    const response = await fetch('http://localhost:8000/user', {
        method: 'POST',
        headers: {
            'Content-Type': 'application/json'
        },
        body: JSON.stringify(signupData)
    })

    return navigateTo('/');
}
</script>

<template>
    <div class="h-screen flex justify-center items-center">
        <form 
            class="bg-white border rounded-md p-4 flex flex-col gap-4 w-[400px]"
            @submit.prevent="onSumbitSignup"
        >
            <h1 class="text-center font-bold text-xl">Signup</h1>

            <input
                v-model="signupForm.username"
                type="text"
                placeholder="username"
                class="border p-2"
            />

            <input
                v-model="signupForm.firstname"
                type="text"
                placeholder="firstname"
                class="border p-2"
            />

            <input
                v-model="signupForm.lastname"
                type="text"
                placeholder="lastname"
                class="border p-2"
            />

            <input
                v-model="signupForm.password"
                type="password"
                placeholder="password"
                class="border p-2"
            />

            <button type="submit" class="bg-blue-500 text-white py-2 mt-2">Signup</button>
        </form>
    </div>
</template>

<style scoped>

</style>