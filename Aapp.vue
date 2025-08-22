<template>
  <div>
   <h1>App </h1>
   <Navbar/>
   <!-- <HomeWelcome /> 
   <Counter /> -->
   <component :is="MyComponent" />
   
   <NuxtPage />
   <hr/>
   <button @click="Toggle">Toggle</button>
  </div>
</template>
 
<script setup>
import Navbar from './components/Navbar.vue';

    const MyComponent = ref(resolveComponent('counter'));
    function Toggle(params) {
      MyComponent.value= resolveComponent('homeWelcome');
    }
</script>

