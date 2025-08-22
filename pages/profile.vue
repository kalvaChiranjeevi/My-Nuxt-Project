 <template>
     <div>
         <h1>Profile</h1>
         <main>
         </main>
     </div>
 </template>
 
 <script setup>
 
 const { data, pending, error, refresh } = await useFetch('https://jsonplaceholder.typicode.com/posts',{
     method: 'get',
 });

 console.log( data, pending, error, refresh);

 </script>
 
