<script setup>
import { ref, onMounted } from 'vue'

const users = ref([])
const newName = ref('')

async function fetchUsers() {
  const response = await fetch('http://localhost:3000/users')
  users.value = await response.json()
}

async function createUser() {
  await fetch('http://localhost:3000/users', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ name: newName.value }),
  })
  newName.value = ''
  await fetchUsers()
}

onMounted(fetchUsers)
</script>

<template>
  <main>
    <h1>Users</h1>
    <form @submit.prevent="createUser">
      <input v-model="newName" placeholder="Name" />
      <button type="submit">Add</button>
    </form>
    <ul>
      <li v-for="user in users" :key="user.id">{{ user.name }}</li>
    </ul>
  </main>
</template>
