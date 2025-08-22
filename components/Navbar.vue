<template>
    <nav class="bg-purple-700">
        <NuxtLink to="/">Home</NuxtLink>
        <NuxtLink to="/about">About</NuxtLink>
        <NuxtLink to="/profile">Profile</NuxtLink>
    </nav> 
    <slot></slot>
    <h1> cart: {{cart.length}}</h1>
</template>

<script setup>
const cart = useCart(1)

</script>