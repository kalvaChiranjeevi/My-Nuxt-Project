<template>
    <div>
        <h1>  {{Fullname}} {{ cart.length }}</h1>
        <button @click="addCard">Buy</button>
    </div>
</template>

<script setup>

const route = useRoute()
const cart = useCart(0);

const  fullname = computed(()=>{
    return  `iphone-${route.params.name.replace('-', '')}` 
})

function addCard(){
    const find = cart.value.find((item)=>{
        return item.name === fullname.value
    })
    console.log("iphone",cart.value)

    if(!find){
        cart.value.push({
        name:`iphone-${route.params.name}`
    })
    }
}

</script>