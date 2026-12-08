<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

const BASE_URL = (import.meta.env.VITE_BACKEND_BASE_URL || 'http://localhost:8080').replace(/\/+$/, '')
const API_URL = `${BASE_URL}/api/tasks`

type TaskStatus = 'Backlog' | 'Doing' | 'Review' | 'Done'

interface Task {
  id: number
  title: string
  description?: string | null
  status: TaskStatus
}

interface ColumnConfig {
  name: TaskStatus
  color: string
}

const columns: ColumnConfig[] = [
  { name: 'Backlog', color: '#9cdcdc' },
  { name: 'Doing', color: '#e67a7a' },
  { name: 'Review', color: '#ffe596' },
  { name: 'Done', color: '#dbe9b6' },
]

const tasks = ref<Task[]>([])
const newTitle = ref('')
const newDescription = ref('')
const isLoading = ref(false)
const isSubmitting = ref(false)
const errorMessage = ref<string | null>(null)

const tasksByStatus = computed(() => {
  const grouped: Record<TaskStatus, Task[]> = {
    Backlog: [],
    Doing: [],
    Review: [],
    Done: [],
  }

  for (const task of tasks.value) {
    if (grouped[task.status]) {
      grouped[task.status].push(task)
    }
  }

  return grouped
})

function getColumnColor(status: TaskStatus): string {
  return columns.find((c) => c.name === status)?.color ?? '#cbd5e1'
}

async function fetchTasks() {
  isLoading.value = true
  errorMessage.value = null

  try {
    const res = await fetch(API_URL)
    if (!res.ok) {
      throw new Error(`Tasks konnten nicht geladen werden (HTTP ${res.status})`)
    }
    tasks.value = await res.json()
  } catch (err) {
    errorMessage.value =
      err instanceof Error ? err.message : 'Verbindung zum Backend fehlgeschlagen.'
  } finally {
    isLoading.value = false
  }
}

async function addTask() {
  const title = newTitle.value.trim()
  const description = newDescription.value.trim()
  if (!title || isSubmitting.value) return

  isSubmitting.value = true
  errorMessage.value = null

  try {
    const res = await fetch(API_URL, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        title,
        description,
        status: 'Backlog' satisfies TaskStatus,
      }),
    })

    if (!res.ok) {
      const details = await res.text()
      throw new Error(`Task konnte nicht angelegt werden (HTTP ${res.status}): ${details}`)
    }

    const created: Task = await res.json()
    tasks.value.push(created)
    newTitle.value = ''
    newDescription.value = ''
  } catch (err) {
    errorMessage.value =
      err instanceof Error ? err.message : 'Fehler beim Anlegen des Tasks.'
  } finally {
    isSubmitting.value = false
  }
}

async function updateStatus(taskId: number, status: TaskStatus) {
  errorMessage.value = null

  try {
    const res = await fetch(`${API_URL}/${taskId}`, {
      method: 'PATCH',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ status }),
    })

    if (!res.ok) {
      const details = await res.text()
      throw new Error(`Status konnte nicht geändert werden (HTTP ${res.status}): ${details}`)
    }

    const updated: Task = await res.json()
    tasks.value = tasks.value.map((t) => (t.id === taskId ? updated : t))
  } catch (err) {
    errorMessage.value =
      err instanceof Error ? err.message : 'Fehler beim Aktualisieren des Status.'
  }
}

async function deleteTask(taskId: number) {
  errorMessage.value = null

  try {
    const res = await fetch(`${API_URL}/${taskId}`, {
      method: 'DELETE',
    })

    if (!res.ok) {
      const details = await res.text()
      throw new Error(`Task konnte nicht gelöscht werden (HTTP ${res.status}): ${details}`)
    }

    tasks.value = tasks.value.filter((t) => t.id !== taskId)
  } catch (err) {
    errorMessage.value =
      err instanceof Error ? err.message : 'Fehler beim Löschen des Tasks.'
  }
}

onMounted(fetchTasks)
</script>

<template>
  <section class="board-container">
    <h1 class="board-title">Kanban Board</h1>

    <form class="task-form" @submit.prevent="addTask">
      <input
        v-model="newTitle"
        class="input-field"
        type="text"
        placeholder="Aufgabe"
        :disabled="isSubmitting"
        required
      />
      <input
        v-model="newDescription"
        class="input-field"
        type="text"
        placeholder="Beschreibung (optional)"
        :disabled="isSubmitting"
      />
      <button class="btn btn-primary" type="submit" :disabled="isSubmitting">
        {{ isSubmitting ? 'Speichert...' : 'Hinzufügen' }}
      </button>
    </form>

    <div v-if="errorMessage" class="alert-error" role="alert">
      {{ errorMessage }}
    </div>

    <p v-if="isLoading" class="status-hint">Lade Tasks...</p>

    <div class="board-columns">
      <div v-for="col in columns" :key="col.name" class="column">
        <div class="column-header" :style="{ backgroundColor: col.color }">
          <span>{{ col.name }}</span>
          <span class="column-count">{{ tasksByStatus[col.name].length }}</span>
        </div>

        <div class="column-content">
          <div
            v-for="task in tasksByStatus[col.name]"
            :key="task.id"
            class="task-card"
            :style="{ borderLeftColor: getColumnColor(task.status) }"
          >
            <div class="task-title">{{ task.title }}</div>
            <p v-if="task.description" class="task-desc">{{ task.description }}</p>

            <div class="task-actions">
              <button
                v-for="target in columns.filter((c) => c.name !== task.status)"
                :key="target.name"
                class="btn btn-chip"
                type="button"
                @click="updateStatus(task.id, target.name)"
              >
                → {{ target.name }}
              </button>

              <button
                class="btn btn-danger"
                type="button"
                @click="deleteTask(task.id)"
              >
                Löschen
              </button>
            </div>
          </div>

          <p v-if="!isLoading && tasksByStatus[col.name].length === 0" class="empty-col">
            Keine Tasks
          </p>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.board-container {
  background-color: #fff1db;
  padding: 20px;
  border-radius: 12px;
  width: 1250px;
  height: 1000px;
  margin: 0 auto;
  font-family: sans-serif;
}

.board-title {
  color: #1e293b;
  text-align: center;
  margin: 0 0 18px;
}

.task-form {
  display: flex;
  gap: 10px;
  margin-bottom: 16px;
  justify-content: center;
  flex-wrap: wrap;
}

.input-field {
  padding: 8px 12px;
  border: 1px solid #cbd5e1;
  border-radius: 6px;
  background-color: #ffffff;
  color: #1e293b;
  min-width: 200px;
}

.btn {
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-size: 0.875rem;
  transition: opacity 0.15s ease, transform 0.1s ease;
}

.btn:hover:not(:disabled) {
  opacity: 0.9;
}

.btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.btn-primary {
  background-color: #1e293b;
  color: #ffffff;
  padding: 8px 14px;
  font-weight: 600;
}

.btn-chip {
  background-color: #f1f5f9;
  color: #334155;
  padding: 4px 8px;
  font-size: 0.78rem;
}

.btn-danger {
  background-color: #fee2e2;
  color: #991b1b;
  padding: 4px 8px;
  font-size: 0.78rem;
  margin-left: auto;
}

.alert-error {
  background-color: #fef2f2;
  border: 1px solid #fecaca;
  color: #991b1b;
  padding: 10px 14px;
  border-radius: 8px;
  margin-bottom: 16px;
  font-size: 0.9rem;
}

.status-hint,
.empty-col {
  color: #64748b;
  font-size: 0.85rem;
  text-align: center;
  margin: 12px 0;
}

.board-columns {
  display: flex;
  gap: 14px;
  align-items: flex-start;
  flex-wrap: wrap;
}

.column {
  flex: 1 1 220px;
  min-width: 0;
  background-color: #fffdf4;
  border-radius: 8px;
  overflow: hidden;
  min-height: 850px;
  display: flex;
  flex-direction: column;
  box-shadow: 0 1px 2px rgba(15, 23, 42, 0.06);
}

.column-header {
  padding: 10px 12px;
  font-weight: bold;
  color: #1e293b;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.column-count {
  background-color: rgba(255, 255, 255, 0.65);
  border-radius: 999px;
  padding: 2px 8px;
  font-size: 0.8rem;
}

.column-content {
  padding: 10px;
  flex: 1;
}

.task-card {
  background-color: #ffffff;
  padding: 12px;
  border-radius: 6px;
  margin-bottom: 10px;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.08);
  color: #334155;
  border-left: 7px solid #cbd5e1;
}

.task-title {
  font-weight: bold;
  margin-bottom: 4px;
  word-break: break-word;
}

.task-desc {
  margin: 0 0 10px;
  font-size: 0.88rem;
  color: #475569;
  word-break: break-word;
}

.task-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
  align-items: center;
}
</style>
