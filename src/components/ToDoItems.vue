<template>
  <li class="todo-item">
    <input type="checkbox" :checked="todo.done" @change="$emit('toggle')" />
    <span :class="{ done: todo.done }">
      {{ todo.text }}
    </span>

    <button @click="$emit('delete')">❌</button>
  </li>
</template>

<script setup>
const props = defineProps({
  todo: {
    type: Object,
    required: true
  }
});

const emit = defineEmits(['delete','toggle'])
</script>

<style scoped>
.todo-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin: 8px 0;
}

.done {
  text-decoration: line-through;
  color: gray;
}
</style>
