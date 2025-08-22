    <template>
        <div>
            <h1> Currency page </h1>
            <button @click="execute">Run</button>
            <button @click="$emit('currency', data)">currency</button>
        </div>
    </template>
    <script setup>

 const {data, execute } = await useFetch(()=>{ 
    return'https://api.exchangerate-api.com/v4/latest/USD'},{
    immediate: false,
    ssr: false,
    transform: (data)=>{
        console.log(data)
        return data
    }
 })
    </script>