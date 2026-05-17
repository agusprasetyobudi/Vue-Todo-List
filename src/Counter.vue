<template>
  <!-- <h1>counts, {{ count }}</h1>
   <button @click="inc">Plus</button>
   <button @click="dec">Min</button>

   <input v-model="username" placeholder="Input Name">
   <p>{{ username }}</p> -->

   <!-- <p v-if="isLogin">Wellcome</p>
   <p v-else>Go to login</p> -->

   <!-- <ul>
    <li v-for="fruit in fruits" :key="fruit">
      {{ fruit }}
    </li>
   </ul> -->
<div class="container">
  <h1>Counter Apps</h1>
  <h2 :class="countStatus">{{ count }}</h2>
  <p class="status">{{ statusText }}</p>

  <div class="buttons">
    <button @click="inc">Inc</button>
    <button @click="dec">Dec</button>
    <button @click="incFive">IncFive</button>
    <button @click="decFive">DecFive</button>
    <button @click="reset">Reset</button>
  </div>
</div>

</template>

<script setup>
// const name = 'dila'
// function sayMe() {
//     alert('Haii Vue')
// }

import {computed, ref} from "vue"
const count = ref(0)
const username = ref('')
const isLogin = ref(true)
const fruits = ['Apel', 'Jeruk', 'Mangga']

function inc() {
  count.value++
}

function dec() {
  count.value--
}
function incFive() {
  count.value +=5
}

function decFive() {
  count.value-=5
}

function reset() {
  count.value = 0
}

const statusText = computed(()=>{
  if (count.value > 0) return 'Nilai Positip'
  if (count.value < 0) return 'Nilai Negatip'
  return 'Nilai Nol'
})

const countStatus = computed(()=>{
  if (count.value > 0) return 'positip'
  if (count.value < 0) return 'negatip'
  return 'zero'
})

</script>

<style scoped>
.container {
  text-align: center;
  margin-top: 50px;
  font-family: Arial, Helvetica, sans-serif;
}

h1{
  margin-bottom: 10px;
}

h2{
  font-size: 40px;
  margin-bottom: 20px;
}

.buttons{
  display: flex;
  justify-content: center;
  gap: 10px;
}

.status{
  font-size: 18px;
  margin-bottom: 24px;
  color: #444;
}

button{
  padding: 10px 15px;
  border: none;
  background: #42b883;
  color: white;
  border-radius: 8px;
  cursor: pointer;
}

button:hover{
  opacity: 0.9;
  transform: translateY(-1px);
}

.reset{
  background: #ff6b6b;
}

.postip{
  color: #2e7d32;
}

.negatip{
  color:#c62829;
}

.zero{
  color: #757575;
}


</style>
