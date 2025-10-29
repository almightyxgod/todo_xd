<template>
  <div class="todo-card" :class="{ completed: todo.completed }">
    <div class="todo-content">
      <h3>{{ todo.title }}</h3>
      <p>{{ todo.text }}</p>
      <slot></slot>
    </div>
    <div class="todo-actions">
      <button @click="toggle" class="toggle-btn">
        {{ todo.completed ? 'Отменить' : 'Выполнить' }}
      </button>
      <button @click="deleteTodo" class="delete-btn">Удалить</button>
    </div>
  </div>
</template>

<script setup lang="ts">
interface Todo {
  id: number;
  title: string;
  text: string;
  completed: boolean;
}

const props = defineProps<{
  todo: Todo
}>();

const emit = defineEmits<{
  delete: [id: number],
  toggle: [id: number]
}>();

function deleteTodo() {
  emit("delete", props.todo.id);
}

function toggle() {
  emit("toggle", props.todo.id);
}
</script>

<style>
.todo-card {
  border: 1px solid #ddd;
  border-radius: 8px;
  padding: 16px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: rgb(218, 218, 218);
}

.todo-card.completed {
  background: rgb(218, 218, 218);
  border-color: #4caf50;
}

.todo-content {
  flex: 1;
}

.todo-content h3 {
  margin: 0 0 8px 0;
  color: #333;
}

.todo-content p {
  margin: 0;
  color: #666;
}

.todo-actions {
  display: flex;
  gap: 8px;
}

.toggle-btn, .delete-btn {
  padding: 6px 12px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

.toggle-btn {
  background: #ff69af;
  color: rgb(0, 0, 0);
}

.delete-btn {
  background: #4635dc;
  color: rgb(0, 0, 0);
}
</style>