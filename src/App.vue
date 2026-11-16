
<script setup lang="ts">
import { ref, onMounted } from 'vue'
import KanbanList from './components/KanbanList.vue'

const BASE_URL = import.meta.env.VITE_BACKEND_BASE_URL

interface Task {
  id: string
  title: string
  description?: string
  status: string
}

interface KanbanTask {
  id: string
  title: string
  description?: string
  status: string
}

const tasks = ref<KanbanTask[]>([])

function mapStatus(status: string): string {
  return status
}

async function loadTasks() {
  try {
    const response = await fetch(`${BASE_URL}/api/tasks`)

    if (!response.ok) {
      throw new Error(`HTTP error: ${response.status}`)
    }

    const result: Task[] = await response.json()

    tasks.value = result.map((t) => ({
      id: t.id,
      title: t.title,
      description: t.description,
      status: mapStatus(t.status),
    }))
  } catch (error) {
    console.error('Error loading tasks:', error)
  }
}

onMounted(() => {
  loadTasks()
})
</script>

<template>
  <main>
    <KanbanList :tasks="tasks" />
  </main>
</template>

<style scoped>
main {
  max-width: 1200px;
  width: 95%;
  margin: 20px auto;
  font-family: sans-serif;
}
</style>
