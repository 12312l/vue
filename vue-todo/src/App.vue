<script setup>
import { ref } from 'vue'

const newTodo = ref("")
const todos = ref([])

const addTodo = () => {
  if (newTodo.value.trim() !== "") {
    todos.value.push(newTodo.value.trim())
    newTodo.value = ""
  }
}

const deleteTodo = (index) => {
  todos.value.splice(index, 1)
}

const clearAll = () => {
  todos.value = []
}
</script>

<template>
  <div class="app">
    <h2>Todo App</h2>
    <div class="input-box">
      <input 
        v-model="newTodo" 
        placeholder="Add your new todo"
        @keyup.enter="addTodo"
      />
      <button @click="addTodo">+</button>
    </div>

    <div class="todo-list">
      <div v-for="(todo, index) in todos" :key="index" class="todo-block">
        <span class="todo-text">{{ todo }}</span>
  <button class="delete" @click="deleteTodo(index)"><i class="fa fa-trash"></i></button>
      </div>
    </div>

    <div v-if="todos.length" class="todo-footer">
      <p class="pending">You have {{ todos.length }} pending tasks</p>
      <button class="clear" @click="clearAll">Clear All</button>
    </div>
  </div>
</template>

<style>
.app {
  /* ...existing code... */
}

body {
  min-height: 100vh;
  margin: 0;
  background: linear-gradient(135deg, #5fd4f4 0%, #6e7ff3 100%);
}
.app {
  width: 350px;
  margin: 50px auto;
  padding: 20px;
  border-radius: 12px;
  background: white;
  box-shadow: 0 4px 10px rgba(0,0,0,0.1);
  text-align: center;
  font-family: sans-serif;
}

.input-box {
  display: flex;
  gap: 8px;
  margin-bottom: 20px;
}

input {
  flex: 1;
  padding: 8px;
  border-radius: 6px;
  border: 1px solid #ccc;
}

button {
  padding: 8px 12px;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-size: 16px;
  transition: background 0.2s, opacity 0.2s;
}

button:hover {
  opacity: 0.8;
}

.input-box button {
  background: #722ed1;
  color: white;
  font-size: 20px;
  font-weight: bold;
  padding: 8px 16px;
}

.todo-list {
  display: flex;
  flex-direction: column;
  gap: 10px;
  margin-bottom: 20px;
}

.todo-block {
  display: flex;
  align-items: center;
  justify-content: space-between;
  background: #f4f4f4;
  border-radius: 8px;
  padding: 10px 16px;
  box-shadow: 0 2px 6px rgba(0,0,0,0.04);
}

.todo-text {
  font-size: 16px;
  color: #333;
}

.delete {
  background: #ff4d4f;
  color: white;
  border-radius: 6px;
  padding: 8px 12px;
  font-size: 18px;
  margin-left: 10px;
  box-shadow: 0 2px 6px rgba(255,77,79,0.12);
}

.clear {
  margin-top: 10px;
  background: #722ed1;
  color: white;
  font-weight: bold;
  border-radius: 6px;
  padding: 8px 16px;
}

.todo-footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-top: 10px;
}
.pending {
  margin: 0;
  font-size: 15px;
  color: #333;
}
</style>
