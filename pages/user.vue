<script setup lang="ts">
const users = ref<any[]>([]);

const getUser = async () => {
    const response = await fetch('http://localhost:8000/user', {
        method: 'GET',
        headers: {
            'Content-Type': 'application/json'
        }
    })

    const data = await response.json();

    users.value = data;
}

onMounted(async () => {
    await getUser();
})
</script>

<template>
    <div class="max-w-[900px] min-w-[900px] mx-auto flex flex-col items-center justify-center h-screen">

        <p class="mb-2">ผู้ใช้งานในระบบทั้งหมด <span class="text-blue-500">{{ users.length }} คน</span></p>

        <table class="w-full">
            <thead>
                <tr class="text-white bg-blue-500">
                    <th class="px-2 py-2 text-start">No</th>
                    <th class="px-2 py-2 text-start">Firstname</th>
                    <th class="px-2 py-2 text-start">Lastname</th>
                </tr>    
            </thead>

            <tbody>
                <tr v-for="item, idx of users" class="hover:bg-gray-50">
                    <td class="pl-2 py-2 border-b">{{ idx + 1 }}</td>
                    <td class="py-2 border-b">{{ item?.firstname }}</td>
                    <td class="py-2 border-b">{{ item?.lastname }}</td>
                </tr>
            </tbody>
        </table>
    </div>
</template>

<style scoped>

</style>