<template>
  <ul>
    <TodoItems v-for="(todo,index) in todos" :key="index" :todo="todo" @delete="emit('delete',index)" @toggle="emit('toggle',index)"/>
  </ul>
</template>

<script setup>
import TodoItems from './ToDoItems.vue';

defineProps({
  todos: Array
})

const emit =  defineEmits(['delete','toggle'])
</script>
