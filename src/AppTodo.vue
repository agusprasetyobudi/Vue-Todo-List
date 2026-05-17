<template>
  <div class="container">
    <h1>Todo Apps</h1>

    <div class="form">
      <input type="text" v-model="newTodo" placeholder="Insert New Todo" @keyup.enter="addTodo">
      <button @click="addTodo">Insert New Todo</button>
    </div>
    <!-- <div class="summary">
      <p>total :{{ totalCount }}</p>
      <p>Selesai :{{ completedCount }}</p>
      <p>Pending :{{ pendingCount }}</p>
    </div> -->
    <!-- Upgrade Version -->

    <div class="summary">
      <div class="card">
        <span>total</span>
        <strong>{{ totalCount }}</strong>
      </div>
      <div class="card">
        <span>Selesai</span>
        <strong>{{ completedCount }}</strong>
      </div>
      <div class="card">
        <span>Pending</span>
        <strong>{{ pendingCount }}</strong>
      </div>
    </div>
    <div class="filters">
      <button :class="{active:filter === 'all'}" @click="setFilter('all')">All</button>
      <button :class="{active:filter === 'done'}" @click="setFilter('done')">Done</button>
      <button :class="{active:filter === 'pending'}" @click="setFilter('pending')">Pending</button>
    </div>
    <div class="actions">
      <button class="danger" @click="clearCompletedTodo">Hapus yang selesai</button>
      <button class="danger-outline" @click="clearAllTodo">Hapus semua</button>
    </div>
    <ul v-if="filterTodos.length" class="todo.list">
      <li v-for="todo in filterTodos" :key="todo.id" class="todo-item">
        <span :class="{done: todo.done}" @click="toggleTodo(todo)">{{ todo.text }}</span>
        <small :class="todo.done ? 'badge done-badge' : 'badge pending-badge'"> {{ todo.done ? 'Done' : 'Pending' }}</small>
        <button class="btn-delete" @click="deleteTodo(todo.id)">Delete</button>
      </li>
    </ul>
    <p v-else class="empty">{{ emptyMessage }}</p>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
const newTodo = ref('')
const filter = ref('all')

const todos = ref([
  {'id':1, 'text':'Belajar Cuyy 1', 'done':false},
  {'id':2, 'text':'Belajar Cuyy 2', 'done':true}
])
const count = ref(3)

function addTodo() {
  const todoText = newTodo.value.trim()

  if(!todoText) return

  todos.value.push({
    id: count,
    text: todoText,
    done: false
  })
  count.value++
  newTodo.value = ''
}

function toggleTodo(todo) {
  todo.done = !todo.done
}

function deleteTodo(id) {
  todos.value = todos.value.filter(todo => todo.id !== id)
}

function clearAllTodo() {
  todos.value = []
}

function clearCompletedTodo(){
  todos.value = todos.value.filter(todos => !todos.done)
}

function setFilter (value){
  filter.value = value
}


const totalCount = computed(()=>{
  return todos.value.length
})

const completedCount = computed(()=>{
  return todos.value.filter(todo => todo.done).length
})

const pendingCount = computed(()=>{
  return todos.value.filter(todo=> !todo.done).length
})

const filterTodos = computed(()=>{
  if(filter.value === 'done') return todos.value.filter(todo=>todo.done)
  if(filter.value === 'pending') return todos.value.filter(todo=>!todo.done)
  return todos.value
})

const emptyMessage = computed(()=>{
  if(!todos.value.length) return 'Belom Ada Todo'
  if(filter.value === 'done') return 'Belum ada Todo yang selesai'
  if(filter.value === 'pending') return 'Belum ada todo yang pending'
  return 'Data tidak tersedia'
})
</script>

<style scoped>
.container{
  max-width: 700px;
  margin: 50px auto;
  padding: 32px;
  font-family: Arial, sans-serif;
  background: #fff;
  border-radius: 16px;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.08);
}

h1{
  text-align: center;
  margin-bottom: 8px;
}

.form{
  display: flex;
  gap: 12px;
  margin-bottom: 20px;
}

/* Addtional Upgrade */
input[type='text'] {
  flex: 1;
  padding: 12px 14px;
  border: 1px solid #dcdcdc;
  border-radius: 10px;
  font-size: 16px;
}

/* input {
  flex: 1;
  padding: 12px;
  border: 1px solid #ccc;
  border-radius: 10px;
  font-size: 16px;
} */
/* ========= */
button {
  padding: 12px 16px;
  border: none;
  background: #42b883;
  color: white;
  border-radius: 10px;
  cursor: pointer;
}
/* Addtional Upgrade */
button:hover:not(:disabled){
  opacity: 0.9;
  transform: translateY(-1px);
}

button:disabled{
  opacity: 0.5;
  cursor: not-allowed;
}

/* ======== */

.summary {
  display: flex;
  justify-content: space-between;
  gap: 12px;
  margin-bottom: 20px;
  flex-wrap: wrap;
  color: #444;
}

/* Addtional Upgrade */

.card{
  padding: 16px;
  border-radius: 14px;
  background: #f7f7f7;
  text-align: center;
}

.card span {
  display: block;
  color: #666;
  margin-bottom: 8px;
}

.card strong {
  font-size: 22px;
}

.filters {
  display: flex;
  gap: 10px;
  margin-bottom: 16px;
  flex-wrap: wrap;
}

.filters button {
  background: #e9ecef;
  color: #333;
}

.filter button.active {
  background: #42b883;
  color: white;
}

.actions {
  display: flex;
  gap: 12px;
  margin-bottom: 20px;
  flex-wrap: wrap;
}

.danger {
  background: #ff6b6b;
}

.danger-outline {
  background: #ffb4b4;
  color: #7a1f1f;
}
/* ======== */
.todo-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.todo-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 12px;
  padding: 14px 16px;
  border: 1px solid #eee;
  border-radius: 12px;
  margin-bottom: 12px;
}
/* Addtional Upgrade */



/* .todo-item span {
  flex: 1;
  cursor: pointer;
} */

.done{
  text-decoration: line-through;
  color: #999;
}

.btn-delete {
  background: #ff6b6b;
}

.empty {
  text-align: center;
  color: #888;
  margin-top: 20px;
}

/* Addtional Upgrade */

@media (max-width: 640px) {
  .form {
    flex-direction: column;
  }

  .summary {
    grid-template-columns: 1fr;
  }

  .todo-item {
    flex-direction: column;
    align-items: stretch;
  }

  .todo-left {
    align-items: flex-start;
  }
}
</style>
