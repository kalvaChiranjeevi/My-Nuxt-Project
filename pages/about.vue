<template>
    <div>
        <h1>About page</h1>
        <button @click="$router.push('/')">Home</button>
        <button @click="Home">Home</button>

    </div>
</template>

<script setup>
    function Home(params) {
        navigateTo('/');
    }

   
</script>
