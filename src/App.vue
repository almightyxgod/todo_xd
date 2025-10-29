<template>
  <div>
    <h1>Список дел</h1>

    <TodoForm @addTodo="addTodo" />

    <p>Всего дел: {{ todosCount }}</p>

    <div class="todos">
      <TodoCard 
        v-for="todo in todos" 
        :key="todo.id"  
        :todo="todo"
        @delete="deleteTodo"
        @toggle="toggleTodo"
      >
        <span v-if="todo.completed">Сделано! </span>
      </TodoCard>
    </div>

    <p v-if="todos.length === 0">Дел нет</p>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from "vue";
import TodoForm from "./components/TodoForm.vue";
import TodoCard from "./components/TodoCard.vue";

interface Todo {
  id: number;
  title: string;
  text: string;
  completed: boolean;
}

const todos = ref<Todo[]>([
  { id: 1, title: "Изучить Vue", text: "Пройти курсы", completed: true },
  { id: 2, title: "Сходить в качалку", text: "Пресс качат, упражнения, 20 подтяг", completed: false },
  { id: 3, title: "Сделать дз", text: "Конспекты написать", completed: false },
  { id: 4, title: "Лечь спать", text: "Плюхнуться в кровать", completed: true },
]);

let nextId = 5;

function addTodo(newTodo: { title: string; text: string }) {
  todos.value.push({
    id: nextId++,
    title: newTodo.title,
    text: newTodo.text,
    completed: false
  });
}

function deleteTodo(todoId: number) {
  todos.value = todos.value.filter(todo => todo.id !== todoId);
}

function toggleTodo(todoId: number) {
  const todo = todos.value.find(todo => todo.id === todoId);
  if (todo) {
    todo.completed = !todo.completed;
  }
}

const todosCount = computed(() => {
  const completed = todos.value.filter(todo => todo.completed).length;
  return `${completed} из ${todos.value.length} выполнено`;
});
</script>

<style>
.todos {
  display: flex;
  gap: 16px;
  flex-direction: column;
}
</style>