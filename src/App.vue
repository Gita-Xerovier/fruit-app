<script setup>
// import api from './services/api'
import { ref, computed, onMounted } from 'vue'

const fruits = ref([])

const editingId = ref(null)
const editedName = ref('')

const newFruit = ref('')

const canAdd = computed(() => {
  return newFruit.value.trim().length > 0 && !isDuplicate.value
})

const SearchQuery = ref('')

const FilteredFruits = computed(() => {
  if (!SearchQuery.value.trim()) return fruits.value

  return fruits.value.filter((fruit) =>
    fruit.name.toLowerCase().includes(SearchQuery.value.toLowerCase()),
  )
})

const SortOrder = ref('asc')
const SortedFruits = computed(() => {
  const list = [...FilteredFruits.value]
  return list.sort((a, b) => {
    if (SortOrder.value === 'asc') {
      return a.name.localeCompare(b.name)
    } else {
      return b.name.localeCompare(a.name)
    }
  })
})

const LastChangeId = ref(null)

const lastDelete = ref(null)
const undoTimer = ref(null)
const showUndo = ref(false)

const theme = ref('dark')

const totalCount = computed(() => fruits.value.length)
const showCount = computed(() => SortedFruits.value.length)
const selectCount = computed(() => selectedID.value.length)

const STORAGE_KEY = 'fruit-app'

function saveToStorage() {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(fruits.value))
}

function loadFromStorage() {
  const data = localStorage.getItem(STORAGE_KEY)
  if (data) {
    fruits.value = JSON.parse(data)
  }
}
function clearSelection() {
  selectedID.value = []
}

function toggletheme() {
  theme.value = theme.value === 'dark' ? 'light' : 'dark'
}
//   function fetchFruits() {
//   try {
//     const res = await api.get('/fruits')
//     fruits.value = res.data
//   } catch (err) {
//     console.error(err)
//     alert('Failed to load fruits')
//   }
// }
onMounted(() => {
  loadFromStorage()
})

function removeFruit(fruit) {
  lastDelete.value = fruit
  showUndo.value = true

  fruits.value = fruits.value.filter((f) => f.id !== fruit.id)
  saveToStorage()

  clearTimeout(undoTimer.value)
  undoTimer.value = setTimeout(() => {
    showUndo.value = false
    lastDelete.value = null
  }, 5000)
}

function startEdit(fruit) {
  if (editingId.value !== null) return
  editingId.value = fruit.id
  editedName.value = fruit.name
}

function saveEdit(id) {
  const fruit = fruits.value.find((f) => f.id === id)

  if (fruit) {
    fruit.name = editedName.value.trim()
    saveToStorage()
  }

  editingId.value = null
  editedName.value = ''
}

function cancelEdit() {
  editingId.value = null
  editedName.value = ''
}

function addFruit() {
  if (!newFruit.value.trim()) return

  fruits.value.push({
    id: Date.now(),
    name: newFruit.value.trim(),
  })

  saveToStorage()
  newFruit.value = ''
}

function undoDelete() {
  if (!lastDelete.value) return

  fruits.value.push(lastDelete.value)
  saveToStorage()

  showUndo.value = false
  lastDelete.value = null
}

//duplicate
const isDuplicate = computed(() => {
  const name = newFruit.value.trim().toLowerCase()
  if (!name) return false
  return fruits.value.some((f) => f.name.toLowerCase() === name)
})

//multi select
const selectedID = ref([])
const hasSelection = computed(() => selectedID.value.length > 0)

function deleteSelected() {
  if (!selectedID.value.length) return
  if (!confirm(`Delete ${selectedID.value.length} fruits?`)) return

  fruits.value = fruits.value.filter((fruit) => !selectedID.value.includes(fruit.id))

  selectedID.value = []
  saveToStorage()
}
</script>

<template>
  <div class="app" :class="theme">
    <div class="section">
      <h2>Fruit List</h2>
      <div class="stats-bar">
        <span>Total: {{ totalCount }}</span>
        <span>Showing: {{ showCount }}</span>
        <span v-if="selectCount > 0" class="selected-pill">
          Selected: {{ selectCount }}
          <button class="clear-btn" @click="clearSelection">Clear</button>
        </span>
        <span v-else> Selected: 0 </span>
      </div>
      <div class="top-controls">
        <button class="secondary" @click="toggletheme">
          {{ theme === 'dark' ? 'Dark' : 'Light' }}
        </button>

        <button class="secondary" @click="SortOrder = SortOrder === 'asc' ? 'desc' : 'asc'">
          Sort: {{ SortOrder === 'asc' ? 'A->Z' : 'Z->A' }}
        </button>
      </div>
      <div class="add-row">
        <input
          v-model="newFruit"
          placeholder="Add a fruit"
          @keyup.enter="addFruit"
          :class="{ error: isDuplicate }"
        />
        <p v-if="isDuplicate" class="error-text">This fruit already exist</p>
        <button @click="addFruit" :disabled="!canAdd">Add</button>
      </div>
      <div class="search-row">
        <input v-model="SearchQuery" placeholder="Search fruits..." style="margin-bottom: 12px" />
      </div>
      <div v-if="hasSelection" class="bulk-row">
        <button class="danger" @click="deleteSelected">
          Delete {{ selectedID.length }} selected
        </button>
      </div>
      <ul>
        <li
          v-for="fruit in SortedFruits"
          :key="fruit.id"
          :class="{ highlight: fruit.id === LastChangeId }"
        >
          <template v-if="editingId === fruit.id">
            <input v-model="editedName" />
            <button @click="saveEdit(fruit.id)">Save</button>
            <button class="secondary" @click="cancelEdit">Cancel</button>
          </template>

          <template v-else>
            <input type="checkbox" class="row-check" :value="fruit.id" v-model="selectedID" />
            <span class="fruit-name">{{ fruit.name }}</span>
            <div class="row-actions">
              <button class="secondary" @click="startEdit(fruit)">Edit</button>
              <button class="danger" @click="removeFruit(fruit)">❌</button>
            </div>
          </template>
        </li>
      </ul>
      <div v-if="showUndo" class="undo-bar">
        <span>Fruit deleted</span>
        <button class="secondary" @click="undoDelete">Undo</button>
      </div>
    </div>
  </div>
</template>

<style scoped>
body,
html,
#app {
  width: 100%;
  height: 100%;
  margin: 0;
}
.top-bar {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
}

.app {
  position: fixed;
  inset: 0;
  width: 100vw;
  height: 100vh;
  background: var(--bg-main);
  overflow-x: hidden;
}

.section {
  width: 100%;
  height: 100%;
  padding: 40px 60px;
  background: var(--panel);
  box-sizing: border-box;
  color: var(--text);
}

h1,
h2,
span,
p {
  margin-bottom: 16px;
  font-weight: 600;
  color: var(--text);
}

input {
  background: var(--input-bg);
  border: 1px solid var(--border);
  color: var(--text);
  padding: 10px 12px;
  border-radius: 8px;
  outline: none;
  width: 100%;
}

input::placeholder {
  color: #9ca3af;
}

button {
  background: #6366f1;
  border: none;
  color: white;
  padding: 12px 20px;
  border-radius: 999px;
  margin-left: 8px;
  cursor: pointer;
  transition: all 0.2s ease;
  font-size: 1rem;
  min-height: 42px;
}

button:hover {
  background: #818cf8;
  transform: translateY(-1px);
}

button.danger {
  background: #ef4444;
}

button.secondary {
  background: #334155;
}

/* List */
ul {
  list-style: none;
  padding: 0;
  margin: 0;
  width: 100%;
}

.sort-row,
.add-row,
.search-row {
  display: flex;
  align-items: center;
  gap: 12px;
}

.add-row input,
.search-row input {
  flex: 1;
}

li {
  display: grid;
  grid-template-columns: auto 1fr auto;
  align-items: center;
  gap: 12px;
  padding: 10px 0;
}

li:hover {
  background: rgba(255, 255, 255, 0.08);
}

li button {
  opacity: 0;
  pointer-events: none;
  transition: 0.2s ease;
}

li:hover button {
  opacity: 1;
  pointer-events: auto;
}

.highlight {
  animation: flash 1.2s ease;
}

@keyframes flash {
  0% {
    background: rgba(34, 197, 94, 0.4);
  }
  100% {
    background: rgba(255, 255, 255, 0.04);
  }
}

button:disabled {
  background: #334155;
  cursor: not-allowed;
  opacity: 0.6;
  transform: none;
}

.fruit-name {
  font-weight: 600;
  letter-spacing: 0.3px;
}

.row-actions {
  display: flex;
  align-items: center;
  gap: 10px;
}

.undo-bar {
  position: fixed;
  bottom: 24px;
  left: 50%;
  transform: translateX(-50%);
  background: rgba(30, 41, 59, 0.95);
  color: white;
  padding: 12px 20px;
  border-radius: 999px;
  display: flex;
  gap: 12px;
  align-items: center;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.4);
  z-index: 9999;
}

.error {
  border: 1px solid #ef4444 !important;
  box-shadow: 0 0 0 1px rgba(239, 68, 68, 0.5);
}

.error-text {
  color: #ef4444;
  font-size: 0.85rem;
  margin-top: 4px;
}

.row-check {
  transform: scale(1.2);
  margin-right: 8px;
}

.bulk-row {
  margin-bottom: 16px;
}

.app.dark {
  --bg-main: linear-gradient(135deg, #0f172a, #020617);
  --panel: rgba(255, 255, 255, 0.06);
  --text: #e5e7eb;
  --input-bg: rgba(255, 255, 255, 0.08);
  --border: rgba(255, 255, 255, 0.15);
}

.app.light {
  --bg-main: linear-gradient(135deg, #f8fafc, #e2e8f0);
  --panel: rgba(0, 0, 0, 0.05);
  --text: #020617;
  --input-bg: rgba(0, 0, 0, 0.05);
  --border: rgba(0, 0, 0, 0.15);
}

.top-controls {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 16px;
}

.stats-bar {
  display: flex;
  gap: 20px;
  margin-bottom: 16px;
  font-size: 0.9rem;
  opacity: 0.85;
}

.stats-bar span {
  background: rgba(255, 255, 255, 0.06);
  padding: 6px 12px;
  border-radius: 999px;
}

.selected-pill {
  display: flex;
  align-items: center;
  gap: 8px;
}

.clear-btn {
  background: #6366f1;
  color: white;
  border: none;
  padding: 6px 14px;
  border-radius: 999px;
  font-size: 0.85rem;
  min-height: 32px;
  cursor: pointer;
  transition: 0.2s ease;
}

.clear-btn:hover {
  background: #818cf8;
  transform: translateY(-1px);
}
</style>
