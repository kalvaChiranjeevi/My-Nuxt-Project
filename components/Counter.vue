<template>
    <div>
     <h1>Counter {{ cont }}</h1>
     <button @click="Increment">Increment</button>
     <button @click="Decrement">Decrement</button>
</div>
</template>

<script setup>
const cont = ref(0);
function  Increment(params) {
  return cont.value++;
}

function Decrement(params) {
  return cont.value--;
}
</script>