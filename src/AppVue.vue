<template>
  <div style="max-width: 400px; margin: auto">
    <h1>To Do List</h1>
    <input v-model="newTodo" placeholder="Add a new todo..." @keyup.enter="addTodo" />

    <button @add="addTodo">Tambah Todo List</button>

    <!-- <ul> -->
      <TodoLists :todos="todos" @delete="removeTodo" @toggle="toggleTodo"/>
      <!-- <TodoItems
        v-for="(todo, index) in todos"
        :key="index"
        :todo="todo"
        @delete="removeTodo(index)"
      /> -->
      <!-- <li v-for="(todo, index) in todos" :key="index">
        {{ todo }}
      </li> -->
      <button v-if="total " @click="clearTodo">Hapus Semua</button>
    <!-- </ul> -->
    <p v-if="total  === 0">Belum ada Todo</p>
  </div>
</template>

<script setup>
import { ref } from "vue";
// import TodoItems from "./components/ToDoItems.vue";
import TodoLists from "./components/TodoList.vue";
import { useTodo } from "./composable/useTodo";
const newTodo = ref("");
// const todos = ref([]);
const {
  todos,
  addTodo,
  removeTodo,
  toggleTodo,
  total
} = useTodo

// const addTodo = () => {
//   if (newTodo.value.trim() !== "") {
//     todos.value.push({
//       text: newTodo.value.trim(),
//       done: false
//     });
//     newTodo.value = "";
//   }
// };

// const removeTodo = (index) => {
//   todos.value.splice(index, 1);
// };

const clearTodo = () => {
  todos.value = [];
};

// const toggleTodo = (index) => {
//   todos.value[index].done = !todos.value[index].done
// }
</script>

<style>
.container {
  max-width: 400px;
  margin: 50px auto;
  font-family: Arial;
}

.input-group {
  display: flex;
  gap: 8px;
}

input {
  flex: 1;
  padding: 8px;
}

button {
  padding: 8px;
  cursor: pointer;
}
</style>
