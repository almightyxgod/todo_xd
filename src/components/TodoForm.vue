<template>
  <div class="todo-form">
    <input 
      v-model="title" 
      placeholder="Название дела" 
      type="text"
    />
    <input 
      v-model="text" 
      placeholder="Описание дела" 
      type="text"
    />
    <button @click="addTodo">Добавить</button>
  </div>
</template>

<script setup lang="ts">
import { ref } from "vue";

const title = ref("");
const text = ref("");

const emit = defineEmits<{
  addTodo: [todo: { title: string; text: string }]
}>();

function addTodo() {
  if (title.value.trim() && text.value.trim()) {
    emit("addTodo", {
      title: title.value,
      text: text.value
    });
    title.value = "";
    text.value = "";
  }
}
</script>

<style>
.todo-form {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}

.todo-form input {
  padding: 8px;
  border: 1px solid #fa4d95;
  border-radius: 4px;
  flex: 1;
}

.todo-form button {
  padding: 8px 16px;
  background: #ff0000;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}
</style>