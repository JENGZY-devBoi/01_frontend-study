<script setup lang="ts">
const loginForm = reactive({
    username: '',
    password: ''
});

const onSumbitLogin = async () => {
    const loginData = {
        username: loginForm.username,
        password: loginForm.password
    };

    const response = await fetch('http://localhost:8000/login', {
        method: 'POST',
        headers: {
            'Content-Type': 'application/json'
        },
        body: JSON.stringify(loginData)
    })

    const data = await response.json();

    return navigateTo('/user');
}
</script>

<template>
    <div class="h-screen flex justify-center items-center">
        <form 
            class="bg-white border rounded-md p-4 flex flex-col gap-4 w-[400px]"
            @submit.prevent="onSumbitLogin"
        >
            <h1 class="text-center font-bold text-xl">Login</h1>

            <input
                v-model="loginForm.username"
                type="text"
                placeholder="username"
                class="border p-2"
            />

            <input
                v-model="loginForm.password"
                type="password"
                placeholder="password"
                class="border p-2"
            />

            <button type="submit" class="bg-blue-500 text-white py-2 mt-2">Login</button>

            <button type="button" class="text-blue-500 underline" @click="navigateTo('/signup')">create account</button>
        </form>
    </div>
</template>

<style scoped>

</style>