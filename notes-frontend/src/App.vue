<script setup>
import { ref, computed, watch, onMounted, onBeforeUnmount, nextTick } from 'vue'

const API_URL = import.meta.env.VITE_API_URL || 'http://localhost:8080/api/notes'

const notes = ref([])
const folders = ref(['General', 'Work', 'Study'])
const isLoading = ref(false)
const errorMessage = ref('')
const showUnsavedModal = ref(false)

// Views and Search
const activeView = ref('all')
const searchQuery = ref('')

// New folder
const showAddFolder = ref(false)
const newFolderName = ref('')

// Folder Carousel Switch
const foldersOpen = ref(true)

// Editor Core State
const selectedNote = ref(null)
const isCreatingNew = ref(false)
const editorTitle = ref('')
const editorFolder = ref('General')
const editorFavorite = ref(false)
const editorCoverImage = ref(null)
const isSaving = ref(false)
const saveStatus = ref('')
let savedSnapshot = ''

const isEditorOpen = computed(() => Boolean(selectedNote.value) || isCreatingNew.value)

// Rich Text DOM and Cover Image Upload References
const editorRef = ref(null)
const coverInputRef = ref(null)

// Image sticker state (movable, rotatable, resizable)
const editorImages = ref([])
const selectedImageId = ref(null)
const fileInputRef = ref(null)
const canvasStageRef = ref(null)

let draggingImg = null
let dragOffsetX = 0
let dragOffsetY = 0

// Delete confirmation pop-up
const deletingNote = ref(null)

// DOMParser will not execute scripts within the notes content or onerror.
const stripHtml = (html) => {
  if (!html) return ''
  return new DOMParser().parseFromString(html, 'text/html').body.textContent || ''
}

// Note order: the backend lacks a sorting field, the order is stored in the browser.
const ORDER_KEY = 'sudu_note_order'

const applyOrder = (list) => {
  let order = []
  try {
    order = JSON.parse(localStorage.getItem(ORDER_KEY)) || []
  } 
  catch { 
    /* Ignore if stored content is corrupted */
     }

  const rank = new Map(order.map((id, i) => [String(id), i]))

  // New, unrecorded notes appear first.
  return [...list].sort((a, b) => (rank.get(String(a.id)) ?? -1) - (rank.get(String(b.id)) ?? -1))
}

const saveOrder = () => {
  localStorage.setItem(ORDER_KEY, JSON.stringify(notes.value.map(n => n.id)))
}

const loadFolders = () => {
  let base = ['General', 'Work', 'Study']
  try {
    base = JSON.parse(localStorage.getItem('sudu_note_folders')) || base
  } 
  catch {
     /* Use default values ​​when stored content is corrupted */
      }

  const fromNotes = notes.value.map(n => n.folder || 'General')
  folders.value = Array.from(new Set(['General', ...base, ...fromNotes]))
}

const saveFolders = () => {
  localStorage.setItem('sudu_note_folders', JSON.stringify(folders.value))
}

const fetchNotes = async () => {
  isLoading.value = true
  errorMessage.value = ''
  try {
    const response = await fetch(API_URL)
    if (!response.ok) throw new Error('Failed to fetch notes')
    const data = await response.json()
    notes.value = applyOrder(data.reverse())
    loadFolders()
  } catch (error) {
    errorMessage.value = 'Unable to connect to backend server (port 8080).'
    console.error(error)
  } finally {
    isLoading.value = false
  }
}

const filteredNotes = computed(() => {
  return notes.value.filter(note => {
    const noteFolder = note.folder || 'General'
    if (activeView.value === 'favorites' && !note.favorite) return false
    if (activeView.value !== 'all' && activeView.value !== 'favorites' && noteFolder !== activeView.value) {
      return false
    }
    if (searchQuery.value.trim()) {
      const q = searchQuery.value.toLowerCase()
      return (
        (note.title || '').toLowerCase().includes(q) ||
        stripHtml(note.content).toLowerCase().includes(q)
      )
    }
    return true
  })
})

const favoriteCount = computed(() => notes.value.filter(n => n.favorite).length)
const getFolderCount = (name) => notes.value.filter(n => (n.folder || 'General') === name).length
const selectedImage = computed(() => editorImages.value.find(img => img.id === selectedImageId.value) || null)

const viewTitle = computed(() =>
  activeView.value === 'all' ? 'All Notes' : activeView.value === 'favorites' ? 'Favorites' : activeView.value
)

/* ================= Left side: Curved file folder carousel ================= */
const wheelItems = computed(() => [
  { key: 'all', label: 'All Notes', icon: '📄', count: notes.value.length },
  { key: 'favorites', label: 'Favorites', icon: '⭐', count: favoriteCount.value },
  ...folders.value.map(f => ({ key: f, label: f, icon: '📁', count: getFolderCount(f), removable: f !== 'General' }))
])

const activeFolderIndex = computed(() =>
  Math.max(0, wheelItems.value.findIndex(i => i.key === activeView.value))
)

const viewportH = ref(window.innerHeight)

const folderStyle = (index) => {

  // Cyclic arrangement: There are folders on both the top and bottom sides of the selected item

  const n = wheelItems.value.length
  let offset = (index - activeFolderIndex.value + n) % n

  if (offset > n / 2) offset -= n
  const hidden = !foldersOpen.value || Math.abs(offset) > 3
  const angle = (offset * 28 * Math.PI) / 180
  const x = foldersOpen.value ? 175 * Math.cos(angle) : 0
  const y = foldersOpen.value ? Math.min(290, viewportH.value * 0.42) * Math.sin(angle) : 0
  const rotate = foldersOpen.value ? offset * 10 : 0
  return {
    transform: `translate(${x}px, ${y}px) translate(-50%, -50%) rotate(${rotate}deg) scale(${foldersOpen.value ? 1 : 0.3})`,
    opacity: hidden ? 0 : 1 - Math.abs(offset) * 0.13,
    pointerEvents: hidden ? 'none' : 'auto',
    visibility: hidden ? 'hidden' : 'visible',
    transitionDelay: `${Math.min(Math.abs(offset), 3) * 30}ms`
  }
}

let folderWheelSum = 0
const onFolderWheel = (event) => {
  if (!foldersOpen.value) return
  folderWheelSum += event.deltaY
  if (Math.abs(folderWheelSum) < 60) return
  const n = wheelItems.value.length
  const next = (activeFolderIndex.value + Math.sign(folderWheelSum) + n) % n
  folderWheelSum = 0
  activeView.value = wheelItems.value[next].key
}

/* ================= Center: Arched Card Carousel ================= */
const stageRef = ref(null)
const stageSize = ref({ w: 900, h: 640 })
const activeIndex = ref(0)
const dragShift = ref(0)
const isDraggingCards = ref(false)
let dragStartX = 0
let cardsMoved = false
let cardWheelSum = 0
let resizeObserver = null

// Horizontal/vertical offset of cards 0, 1, 2, 3, 4, and 5 from the center
const ARC_X = [0, 135, 225, 295, 355, 405]
const ARC_Y = [0, 70, 150, 240, 340, 450]

// Collapsing the folder frees up space, allowing the cards to spread out a bit.
const ARC_X_WIDE = [0, 215, 400, 560, 690, 800]

const lerp = (table, d) => {
  const i = Math.min(Math.floor(d), table.length - 2)
  return table[i] + (table[i + 1] - table[i]) * (d - i)
}

const arcScale = computed(() => {
  const { w, h } = stageSize.value
  return foldersOpen.value
    ? Math.max(0.55, Math.min(1.15, w / 960, h / 600))
    : Math.max(0.55, Math.min(1.45, w / 1000, h / 430))
})

// Arrange them in a cycle so that there are cards on both the left and right sides.
const cardOffset = (index) => {
  const n = filteredNotes.value.length
  let d = (((index - activeIndex.value) % n) + n) % n
  if (d > n / 2) d -= n
  return d + dragShift.value
}

const cardStyle = (index) => {
  const offset = cardOffset(index)
  const d = Math.min(Math.abs(offset), 5)
  const s = arcScale.value
  const x = Math.sign(offset) * lerp(foldersOpen.value ? ARC_X : ARC_X_WIDE, d) * s
  const y = lerp(ARC_Y, d) * s
  const hidden = Math.abs(offset) > 4.5
  return {
    transform: `translate(-50%, 0) translate(${x}px, ${y}px) scale(${s})`,
    zIndex: 100 - Math.round(d * 10),
    opacity: hidden ? 0 : 1,
    visibility: hidden ? 'hidden' : 'visible'
  }
}

const moveCards = (step) => {
  const n = filteredNotes.value.length
  if (n) activeIndex.value = (((activeIndex.value + step) % n) + n) % n
}

const onCardWheel = (event) => {
  cardWheelSum += Math.abs(event.deltaX) > Math.abs(event.deltaY) ? event.deltaX : event.deltaY
  if (Math.abs(cardWheelSum) < 50) return
  moveCards(Math.sign(cardWheelSum))
  cardWheelSum = 0
}

// Quickly drag = turn the page; press and hold for a moment = pick up this note
const HOLD_MS = 300
let holdTimer = null
let edgeTimer = null
let edgeDir = 0
const dragNote = ref(null)
const ghostPos = ref({ x: 0, y: 0 })
const dropNoteId = ref(null)
const dropFolder = ref(null)

const startDragCards = (event) => {
  if (event.button !== 0) return
  stopCardListeners()
  dragStartX = event.clientX
  cardsMoved = false
  isDraggingCards.value = true
  ghostPos.value = { x: event.clientX, y: event.clientY }

  const id = event.target.closest('[data-note-id]')?.dataset.noteId
  if (id) {
    holdTimer = setTimeout(() => {
      dragNote.value = notes.value.find(n => String(n.id) === id) || null
      if (!dragNote.value) return
      cardsMoved = true
      dragShift.value = 0
      isDraggingCards.value = false
    }, HOLD_MS)
  }

  window.addEventListener('pointermove', onDragCards)
  window.addEventListener('pointerup', stopDragCards)
  window.addEventListener('pointercancel', cancelDragCards)
}

const stopEdgePaging = () => {
  clearInterval(edgeTimer)
  edgeTimer = null
  edgeDir = 0
}

// Automatically turn the page when holding a note near the left or right edge.
const updateEdgePaging = (x, overTarget) => {
  const rect = stageRef.value.getBoundingClientRect()
  let dir = 0
  if (!overTarget && x > rect.right - 90) dir = 1
  else if (!overTarget && x >= rect.left && x < rect.left + 90) dir = -1
  if (dir === edgeDir) return
  stopEdgePaging()
  edgeDir = dir
  if (dir) edgeTimer = setInterval(() => moveCards(dir), 600)
}

const onDragCards = (event) => {
  const dx = event.clientX - dragStartX
  ghostPos.value = { x: event.clientX, y: event.clientY }

  if (!dragNote.value) {
    if (Math.abs(dx) > 6) {
      cardsMoved = true
      clearTimeout(holdTimer)
    }
    if (cardsMoved) dragShift.value = dx / (135 * arcScale.value)
    return
  }

  const under = document.elementFromPoint(event.clientX, event.clientY)
  if (under?.closest('.menu-btn')) foldersOpen.value = true
  const folder = under?.closest('[data-folder]')?.dataset.folder
  const noteId = under?.closest('[data-note-id]')?.dataset.noteId
  dropFolder.value = folder && folder !== (dragNote.value.folder || 'General') ? folder : null
  dropNoteId.value = noteId && noteId !== String(dragNote.value.id) ? noteId : null
  updateEdgePaging(event.clientX, Boolean(folder || noteId))
}

const stopCardListeners = () => {
  clearTimeout(holdTimer)
  stopEdgePaging()
  window.removeEventListener('pointermove', onDragCards)
  window.removeEventListener('pointerup', stopDragCards)
  window.removeEventListener('pointercancel', cancelDragCards)
}

const cancelDragCards = () => {
  stopCardListeners()
  dragNote.value = null
  dropFolder.value = null
  dropNoteId.value = null
  dragShift.value = 0
  isDraggingCards.value = false
}

const stopDragCards = () => {
  const note = dragNote.value
  const folder = dropFolder.value
  const targetId = dropNoteId.value
  const step = note ? 0 : -Math.round(dragShift.value)
  cancelDragCards()
  if (note && folder) moveToFolder(note, folder)
  else if (note && targetId) reorderNote(note, targetId)
  else moveCards(step)
}

// Insert the note at the position of the target note.
const reorderNote = (note, targetId) => {
  const list = [...notes.value]
  const from = list.findIndex(n => n.id === note.id)
  const to = list.findIndex(n => String(n.id) === targetId)
  if (from < 0 || to < 0) return
  list.splice(to, 0, ...list.splice(from, 1))
  notes.value = list
  saveOrder()
  activeIndex.value = Math.max(0, filteredNotes.value.findIndex(n => n.id === note.id))
}

const moveToFolder = async (note, folder) => {
  try {
    const res = await fetch(`${API_URL}/${note.id}`, {
      method: 'PUT',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ ...note, folder })
    })
    if (!res.ok) throw new Error('Failed to move note')
    const updated = await res.json()
    const idx = notes.value.findIndex(n => n.id === updated.id)
    if (idx !== -1) notes.value[idx] = updated
    showToast(`Moved to ${folder}`)
  } catch (error) {
    alert('Error moving note: ' + error.message)
  }
}

const onCardClick = (note, index) => {
  if (cardsMoved) return
  if (index === activeIndex.value) selectNote(note)
  else activeIndex.value = index
}

watch([activeView, searchQuery], () => { activeIndex.value = 0 })
watch(() => filteredNotes.value.length, (n) => {
  if (activeIndex.value >= n) activeIndex.value = Math.max(0, n - 1)
})

/* ================= Adding and deleting folders ================= */
const addFolder = () => {
  const name = newFolderName.value.trim()
  if (!name) return
  if (!folders.value.includes(name)) {
    folders.value.push(name)
    saveFolders()
  }
  activeView.value = name
  newFolderName.value = ''
  showAddFolder.value = false
}

const deleteFolder = async (folderName) => {
  if (folderName === 'General') return
  if (!window.confirm(`Delete folder "${folderName}"? Its notes will move to General.`)) return
  const notesInFolder = notes.value.filter(n => n.folder === folderName)
  let failed = false
  for (const n of notesInFolder) {
    try {
      const res = await fetch(`${API_URL}/${n.id}`, {
        method: 'PUT',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ ...n, folder: 'General' })
      })
      if (res.ok) n.folder = 'General'
      else failed = true
    } catch (e) {
      failed = true
      console.error(e)
    }
  }
  if (failed) {
    alert('Some notes could not be moved, so the folder was kept.')
    return
  }
  folders.value = folders.value.filter(f => f !== folderName)
  saveFolders()
  if (activeView.value === folderName) activeView.value = 'all'
}

/* ================= Editor ================= */
const buildPayload = () => ({
  title: editorTitle.value.trim() || 'Untitled Note',
  content: editorRef.value ? editorRef.value.innerHTML : '',
  folder: editorFolder.value || 'General',
  favorite: editorFavorite.value,
  coverImage: editorCoverImage.value,
  imagesJson: editorImages.value.length > 0 ? JSON.stringify(editorImages.value) : null
})

const openEditor = async (html) => {
  selectedImageId.value = null
  saveStatus.value = ''
  await nextTick()
  if (editorRef.value) editorRef.value.innerHTML = html
  savedSnapshot = JSON.stringify(buildPayload())
}

const startNewNote = async () => {
  selectedNote.value = null
  isCreatingNew.value = true
  editorTitle.value = ''
  editorFolder.value = (activeView.value !== 'all' && activeView.value !== 'favorites')
    ? activeView.value
    : 'General'
  editorFavorite.value = activeView.value === 'favorites'
  editorCoverImage.value = null
  editorImages.value = []
  await openEditor('')
}

const selectNote = async (note) => {
  selectedNote.value = note
  isCreatingNew.value = false
  editorTitle.value = note.title || ''
  editorFolder.value = note.folder || 'General'
  editorFavorite.value = Boolean(note.favorite)
  editorCoverImage.value = note.coverImage || null

  try {
    editorImages.value = note.imagesJson ? JSON.parse(note.imagesJson) : []
  } catch {
    editorImages.value = []
  }

  await openEditor(note.content || '')
}

const resetEditor = () => {
  selectedNote.value = null
  isCreatingNew.value = false
}

const closeEditor = () => {
  const dirty = JSON.stringify(buildPayload()) !== savedSnapshot
  if (dirty) {
    showUnsavedModal.value = true
    return
  }
  resetEditor()
}

const confirmCloseEditor = () => {
  showUnsavedModal.value = false
  resetEditor()
}

// Text Formatting and Alignment Commands
const formatText = (command, value = null) => {
  editorRef.value?.focus()
  document.execCommand(command, false, value)
}

// Toggleable highlighting feature: clicking again on an already highlighted item will remove the highlight.
const toggleHighlight = () => {
  editorRef.value?.focus()
  const selection = window.getSelection()
  if (!selection || selection.rangeCount === 0) return

  let isHighlighted = false
  let node = selection.anchorNode

  // Check upwards to see if the currently selected text is within a yellow highlighted background.
  while (node && node !== editorRef.value) {
    if (node.nodeType === Node.ELEMENT_NODE) {
      const bg = window.getComputedStyle(node).backgroundColor
      if (bg === 'rgb(254, 240, 138)' || bg === 'rgb(255, 255, 0)') {
        isHighlighted = true
        break
      }
    }
    node = node.parentNode
  }

  document.execCommand('hiliteColor', false, isHighlighted ? 'transparent' : '#fef08a')
}

// Upload a background cover image for the card
const triggerCoverUpload = () => coverInputRef.value?.click()

const handleCoverUpload = (event) => {
  const file = event.target.files?.[0]
  if (!file) return
  const reader = new FileReader()
  reader.onload = (e) => { editorCoverImage.value = e.target.result }
  reader.readAsDataURL(file)
  event.target.value = ''
}

const removeCoverImage = () => { editorCoverImage.value = null }

// Upload the sticker image for the main content
const triggerImageUpload = () => fileInputRef.value?.click()

const handleImageUpload = (event) => {
  const file = event.target.files?.[0]
  if (!file) return
  const reader = new FileReader()
  reader.onload = (e) => {
    const id = Date.now() + Math.random().toString(16).slice(2)
    editorImages.value.push({
      id,
      src: e.target.result,
      x: 40 + (editorImages.value.length % 4) * 24,
      y: 120 + (editorImages.value.length % 4) * 24,
      width: 220,
      rotation: 0
    })
    selectedImageId.value = id
  }
  reader.readAsDataURL(file)
  event.target.value = ''
}

const startDragImage = (img, event) => {
  event.preventDefault()
  event.stopPropagation()
  selectedImageId.value = img.id
  draggingImg = img

  const stageRect = canvasStageRef.value.getBoundingClientRect()
  dragOffsetX = event.clientX - stageRect.left - img.x
  dragOffsetY = event.clientY - stageRect.top - img.y

  window.addEventListener('pointermove', onDragImage)
  window.addEventListener('pointerup', stopDragImage)
}

const onDragImage = (event) => {
  if (!draggingImg || !canvasStageRef.value) return
  const stageRect = canvasStageRef.value.getBoundingClientRect()
  draggingImg.x = Math.max(0, Math.round(event.clientX - stageRect.left - dragOffsetX))
  draggingImg.y = Math.max(0, Math.round(event.clientY - stageRect.top - dragOffsetY))
}

const stopDragImage = () => {
  draggingImg = null
  window.removeEventListener('pointermove', onDragImage)
  window.removeEventListener('pointerup', stopDragImage)
}

const removeSelectedImage = () => {
  if (!selectedImageId.value) return
  editorImages.value = editorImages.value.filter(img => img.id !== selectedImageId.value)
  selectedImageId.value = null
}

/* ================= CRUD ================= */
const toast = ref('')
let toastTimer = null
const showToast = (message) => {
  toast.value = message
  clearTimeout(toastTimer)
  toastTimer = setTimeout(() => { toast.value = '' }, 2000)
}

const saveNote = async () => {
  isSaving.value = true
  saveStatus.value = ''
  const payload = buildPayload()

  try {
    if (isCreatingNew.value || !selectedNote.value) {
      const res = await fetch(API_URL, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(payload)
      })
      if (!res.ok) throw new Error('Failed to create note')
      const created = await res.json()
      notes.value.unshift(created)
      saveOrder()
      searchQuery.value = ''
      await nextTick()
      activeIndex.value = Math.max(0, filteredNotes.value.findIndex(n => n.id === created.id))
      resetEditor()
      showToast('Note created')
      return
    } else {
      const res = await fetch(`${API_URL}/${selectedNote.value.id}`, {
        method: 'PUT',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(payload)
      })
      if (!res.ok) throw new Error('Failed to update note')
      const updated = await res.json()
      const idx = notes.value.findIndex(n => n.id === updated.id)
      if (idx !== -1) notes.value[idx] = updated
      selectedNote.value = updated
    }
    savedSnapshot = JSON.stringify(payload)
    saveStatus.value = 'Saved!'
    setTimeout(() => { saveStatus.value = '' }, 2000)
  } catch (error) {
    alert('Error saving note: ' + error.message)
  } finally {
    isSaving.value = false
  }
}

const toggleFavorite = async (note) => {
  try {
    const res = await fetch(`${API_URL}/${note.id}`, {
      method: 'PUT',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ ...note, favorite: !note.favorite })
    })
    if (!res.ok) throw new Error('Failed to update favorite')
    const updated = await res.json()
    const idx = notes.value.findIndex(n => n.id === updated.id)
    if (idx !== -1) notes.value[idx] = updated
  } catch (error) {
    alert('Error updating favorite: ' + error.message)
  }
}

const confirmDelete = (note) => { deletingNote.value = note }

const deleteNote = async () => {
  const deletedId = deletingNote.value?.id
  if (!deletedId) return
  deletingNote.value = null
  try {
    const res = await fetch(`${API_URL}/${deletedId}`, { method: 'DELETE' })
    if (!res.ok) throw new Error('Failed to delete note')
    notes.value = notes.value.filter(n => n.id !== deletedId)
    if (selectedNote.value?.id === deletedId) resetEditor()
  } catch (error) {
    alert('Error deleting note: ' + error.message)
  }
}

const formatDate = (dateString) => {
  if (!dateString) return 'Just now'
  return new Date(dateString).toLocaleDateString('en-MY', { dateStyle: 'medium' })
}

/* ================= Keyboard and Lifecycle ================= */
const onKeydown = (event) => {
  if (deletingNote.value) {
    if (event.key === 'Escape') deletingNote.value = null
    return
  }
  if (isEditorOpen.value) {
    if (event.key === 'Escape') closeEditor()
    return
  }
  if (event.key === 'Escape') cancelDragCards()
  if (dragNote.value) return
  if (event.target.closest?.('input, textarea, select')) return
  if (event.key === 'ArrowLeft') moveCards(-1)
  if (event.key === 'ArrowRight') moveCards(1)
}

const onResize = () => { viewportH.value = window.innerHeight }

onMounted(() => {
  fetchNotes()
  window.addEventListener('keydown', onKeydown)
  window.addEventListener('resize', onResize)
  resizeObserver = new ResizeObserver(([entry]) => {
    stageSize.value = { w: entry.contentRect.width, h: entry.contentRect.height }
  })
  resizeObserver.observe(stageRef.value)
})

onBeforeUnmount(() => {
  window.removeEventListener('keydown', onKeydown)
  window.removeEventListener('resize', onResize)
  resizeObserver?.disconnect()
  stopDragImage()
  stopCardListeners()
  clearTimeout(toastTimer)
})
</script>

<template>
  <div class="app-shell text-slate-800 text-left">
    <!-- Top bar -->
    <header class="absolute top-0 right-0 z-30 flex items-center gap-3 p-5">
      <div class="glass flex items-center gap-2 rounded-full px-4 py-2.5">
        <span class="text-slate-400 text-sm">🔍</span>
        <input
          v-model="searchQuery"
          type="text"
          placeholder="Search notes..."
          class="w-40 md:w-56 bg-transparent text-sm focus:outline-none"
        />
      </div>
      <button @click="startNewNote" class="primary-btn rounded-full px-5 py-2.5 text-sm font-semibold cursor-pointer whitespace-nowrap">
        + New Note
      </button>
    </header>

    <!-- Left side: Curved file folder carousel -->
    <div class="folder-zone" :class="{ closed: !foldersOpen }" @wheel.prevent="onFolderWheel">
      <div class="hub">
        <div
          v-for="(item, i) in wheelItems"
          :key="item.key"
          class="folder-slot"
          :style="folderStyle(i)"
        >
          <button
            class="folder-card group"
            :class="{ active: activeView === item.key, 'drop-target': dropFolder === item.key }"
            :data-folder="item.key === 'all' || item.key === 'favorites' ? null : item.key"
            @click="activeView = item.key"
          >
            <span class="text-lg">{{ item.icon }}</span>
            <span class="flex-1 truncate text-left">{{ item.label }}</span>
            <span class="folder-count">{{ item.count }}</span>
          </button>
          <button
            v-if="item.removable && activeView === item.key"
            class="folder-delete"
            title="Delete folder"
            @click="deleteFolder(item.key)"
          >×</button>
        </div>
      </div>

      <button
        class="menu-btn"
        :title="foldersOpen ? 'Hide folders' : 'Show folders'"
        :aria-expanded="foldersOpen"
        @click="foldersOpen = !foldersOpen; showAddFolder = false"
      >
        <span></span><span></span><span></span><span></span>
      </button>

      <Transition name="fade">
        <div v-if="foldersOpen" class="absolute top-5 left-5 z-10">
          <form v-if="showAddFolder" @submit.prevent="addFolder" class="glass flex gap-1 rounded-full p-1.5">
            <input
              v-model="newFolderName"
              type="text"
              placeholder="Folder name..."
              autofocus
              class="w-32 bg-transparent px-3 text-sm focus:outline-none"
            />
            <button type="submit" class="primary-btn rounded-full px-3 py-1.5 text-xs font-semibold cursor-pointer">Add</button>
            <button type="button" @click="showAddFolder = false" class="px-2 text-slate-400 cursor-pointer">×</button>
          </form>
          <button v-else @click="showAddFolder = true" class="glass rounded-full px-4 py-2.5 text-sm font-medium text-indigo-700 cursor-pointer">
            + New Folder
          </button>
        </div>
      </Transition>
    </div>

    <!-- Center: Arched card -->
    <main class="stage-wrap" :class="{ wide: !foldersOpen }">
      <div class="stage-title">
        <h1 class="text-3xl font-extrabold tracking-tight text-slate-900">{{ viewTitle }}</h1>
        <p class="text-sm text-slate-400 mt-1">{{ filteredNotes.length }} notes · scroll or drag to browse · hold a card to move it</p>
      </div>

      <div
        ref="stageRef"
        class="stage"
        :class="{ dragging: isDraggingCards }"
        @wheel.prevent="onCardWheel"
        @pointerdown="startDragCards"
        @contextmenu.prevent
      >
        <div v-if="errorMessage" class="stage-message">
          <p class="mb-3 text-rose-600">⚠️ {{ errorMessage }}</p>
          <button @click="fetchNotes" class="primary-btn rounded-full px-5 py-2 text-sm cursor-pointer">Retry</button>
        </div>
        <div v-else-if="isLoading" class="stage-message">Loading notes...</div>
        <div v-else-if="filteredNotes.length === 0" class="stage-message">
          <p class="text-4xl mb-2">📂</p>
          <p class="mb-4">No notes here yet</p>
          <button @click="startNewNote" class="primary-btn rounded-full px-5 py-2 text-sm cursor-pointer">+ Create New Note</button>
        </div>

        <template v-else>
          <article
            v-for="(note, i) in filteredNotes"
            :key="note.id"
            :data-note-id="note.id"
            class="note-card"
            :class="[`tone-${Number(note.id) % 5 || 0}`, { center: i === activeIndex, covered: note.coverImage, lifted: dragNote?.id === note.id, 'drop-target': dropNoteId === String(note.id) }]"
            :style="cardStyle(i)"
            @click="onCardClick(note, i)"
          >
            <div
              class="note-inner"
              :style="note.coverImage ? { backgroundImage: `linear-gradient(to top, rgba(15,23,42,.8), rgba(15,23,42,.15)), url('${note.coverImage}')` } : {}"
            >
              <div class="flex items-start justify-between gap-2">
                <h3 class="font-bold text-lg leading-snug line-clamp-2">{{ note.title || 'Untitled Note' }}</h3>
                <button
                  class="star-btn"
                  :title="note.favorite ? 'Remove favorite' : 'Add favorite'"
                  @pointerdown.stop
                  @click.stop="toggleFavorite(note)"
                >{{ note.favorite ? '⭐' : '☆' }}</button>
              </div>
              <p class="note-preview line-clamp-5">{{ stripHtml(note.content) }}</p>
              <div class="mt-auto space-y-1 text-xs opacity-80">
                <p class="truncate">📁 {{ note.folder || 'General' }}</p>
                <p>{{ formatDate(note.createdAt) }}</p>
              </div>
            </div>
          </article>
        </template>
      </div>

      <div v-if="filteredNotes.length > 1" class="pager glass">
        <button @click="moveCards(-1)" aria-label="Previous note">‹</button>
        <span>{{ activeIndex + 1 }} / {{ filteredNotes.length }}</span>
        <button @click="moveCards(1)" aria-label="Next note">›</button>
      </div>
    </main>

    <!-- Note being dragged -->
    <div v-if="dragNote" class="drag-ghost" :style="{ left: ghostPos.x + 'px', top: ghostPos.y + 'px' }">
      <p class="font-bold truncate">{{ dragNote.title || 'Untitled Note' }}</p>
      <p class="text-xs opacity-80 truncate">
        {{ dropFolder ? `Move to ${dropFolder}` : dropNoteId ? 'Insert here' : 'Drop on a card or folder' }}
      </p>
    </div>

    <Transition name="fade">
      <div v-if="toast" class="toast" role="status">✓ {{ toast }}</div>
    </Transition>

    <!-- Editor Overlay -->
    <Transition name="pop">
      <div v-if="isEditorOpen" class="fixed inset-0 z-40 flex items-center justify-center bg-slate-900/30 backdrop-blur-sm p-3 md:p-6" @pointerdown.self="closeEditor">
        <section class="editor-panel flex h-full w-full max-w-5xl flex-col overflow-hidden rounded-3xl bg-white shadow-2xl">
          <!-- Top Save Bar -->
          <header class="px-5 py-3 border-b border-slate-100 flex flex-wrap items-center justify-between gap-3 shrink-0">
            <div class="flex items-center gap-2 flex-wrap">
              <button @click="closeEditor" class="chip">← Back</button>
              <label class="chip">
                📁
                <select v-model="editorFolder" class="bg-transparent focus:outline-none cursor-pointer">
                  <option v-for="folder in folders" :key="folder" :value="folder">{{ folder }}</option>
                </select>
              </label>
              <button @click="editorFavorite = !editorFavorite" class="chip" :class="{ 'chip-amber': editorFavorite }">
                {{ editorFavorite ? '⭐ Favorited' : '☆ Favorite' }}
              </button>
              <input ref="coverInputRef" type="file" accept="image/*" class="hidden" @change="handleCoverUpload" />
              <button @click="triggerCoverUpload" class="chip">🌄 {{ editorCoverImage ? 'Change Cover' : 'Card Cover' }}</button>
              <button v-if="editorCoverImage" @click="removeCoverImage" class="chip !text-rose-500">Remove Cover</button>
            </div>

            <div class="flex items-center gap-2 ml-auto">
              <span v-if="saveStatus" class="text-xs font-medium text-emerald-600">✓ {{ saveStatus }}</span>
              <button v-if="selectedNote && !isCreatingNew" @click="confirmDelete(selectedNote)" class="chip !bg-transparent !text-rose-600">Delete</button>
              <button @click="saveNote" :disabled="isSaving" class="primary-btn rounded-full px-5 py-2 text-xs font-semibold disabled:opacity-50 cursor-pointer">
                {{ isSaving ? 'Saving...' : (isCreatingNew ? 'Create Note' : 'Save Changes') }}
              </button>
            </div>
          </header>

          <!-- Toolbar -->
          <div class="px-5 py-2 border-b border-slate-100 flex flex-wrap items-center gap-1 shrink-0">
            <button @mousedown.prevent="formatText('bold')" title="Bold" class="tool font-extrabold">B</button>
            <button @mousedown.prevent="formatText('underline')" title="Underline" class="tool underline">U</button>
            <button @mousedown.prevent="formatText('strikeThrough')" title="Strikethrough" class="tool line-through">S</button>
            <button @mousedown.prevent="toggleHighlight" title="Toggle Highlight" class="tool">🖍 Highlight</button>
            <button @mousedown.prevent="formatText('insertUnorderedList')" title="Bullet List" class="tool">• List</button>
            <span class="mx-2 h-5 w-px bg-slate-200"></span>
            <button @mousedown.prevent="formatText('justifyLeft')" title="Align Left" class="tool">⬅ Left</button>
            <button @mousedown.prevent="formatText('justifyCenter')" title="Align Center" class="tool">↔ Center</button>
            <button @mousedown.prevent="formatText('justifyRight')" title="Align Right" class="tool">➡ Right</button>
            <span class="mx-2 h-5 w-px bg-slate-200"></span>
            <input ref="fileInputRef" type="file" accept="image/*" class="hidden" @change="handleImageUpload" />
            <button @click="triggerImageUpload" class="tool">🖼️ Add Image</button>
          </div>

          <!-- Select the image control bar -->
          <div v-if="selectedImage" class="px-5 py-2 bg-indigo-50 flex flex-wrap items-center gap-4 text-xs text-indigo-900 shrink-0">
            <label class="flex items-center gap-2">
              <span>Rotate: {{ selectedImage.rotation }}°</span>
              <input v-model.number="selectedImage.rotation" type="range" min="-180" max="180" class="w-28 accent-indigo-600" />
            </label>
            <label class="flex items-center gap-2">
              <span>Size: {{ selectedImage.width }}px</span>
              <input v-model.number="selectedImage.width" type="range" min="80" max="600" class="w-28 accent-indigo-600" />
            </label>
            <button @click="removeSelectedImage" class="ml-auto px-3 py-1 rounded-full bg-rose-100 text-rose-700 font-medium cursor-pointer">Remove Image</button>
          </div>

          <!-- Main Editing Area -->
          <div class="flex-1 overflow-y-auto p-4 md:p-6 bg-slate-50" @click="selectedImageId = null">
            <div ref="canvasStageRef" class="relative max-w-4xl min-h-[600px] mx-auto bg-white rounded-2xl shadow-sm p-8 overflow-hidden">
              <input
                v-model="editorTitle"
                type="text"
                placeholder="Note title..."
                class="relative z-10 w-full text-3xl font-extrabold text-slate-900 placeholder-slate-300 focus:outline-none mb-4 bg-transparent"
              />
              <div
                ref="editorRef"
                contenteditable="true"
                data-placeholder="Start writing your note here..."
                class="rich-editor relative z-10 min-h-[420px] text-base text-slate-700 leading-relaxed focus:outline-none"
              ></div>

              <!-- Movable and rotatable sticker images -->
              <div
                v-for="img in editorImages"
                :key="img.id"
                :style="{ left: img.x + 'px', top: img.y + 'px', width: img.width + 'px', transform: `rotate(${img.rotation}deg)` }"
                @pointerdown="startDragImage(img, $event)"
                @click.stop="selectedImageId = img.id"
                class="absolute z-20 rounded-xl shadow-md select-none cursor-move touch-none"
                :class="selectedImageId === img.id ? 'ring-2 ring-indigo-500' : 'hover:ring-2 hover:ring-indigo-300'"
              >
                <img :src="img.src" draggable="false" class="w-full h-auto rounded-xl block" />
              </div>
            </div>
          </div>
        </section>
      </div>
    </Transition>

    <!-- Remove the secondary confirmation pop-up -->
    <Transition name="pop">
      <div v-if="deletingNote" class="fixed inset-0 z-50 flex items-center justify-center bg-slate-900/40 backdrop-blur-sm p-4">
        <div class="bg-white rounded-3xl max-w-sm w-full p-6 shadow-2xl text-center">
          <div class="w-12 h-12 rounded-full bg-rose-100 flex items-center justify-center mx-auto mb-4 text-xl">🗑️</div>
          <h3 class="text-lg font-bold text-slate-900 mb-1">Delete this note?</h3>
          <p class="text-sm text-slate-500 mb-6">
            Are you sure you want to delete <span class="font-semibold text-slate-700">"{{ deletingNote.title }}"</span>? This action cannot be undone.
          </p>
          <div class="flex gap-3">
            <button @click="deletingNote = null" class="flex-1 px-4 py-2 rounded-full bg-slate-100 hover:bg-slate-200 font-medium cursor-pointer">Cancel</button>
            <button @click="deleteNote" class="flex-1 px-4 py-2 rounded-full bg-rose-600 hover:bg-rose-700 text-white font-medium cursor-pointer">Yes, Delete</button>
          </div>
        </div>
      </div>
    </Transition>
    
    <div
    v-if="showUnsavedModal"
    class="fixed inset-0 z-[100] flex items-center justify-center bg-black/40 backdrop-blur-sm"
  >
    <div class="w-full max-w-sm rounded-2xl bg-white p-6 shadow-xl">
      <h3 class="text-lg font-semibold text-gray-900">Unsaved changes</h3>
      <p class="mt-2 text-sm text-gray-600">You have unsaved changes. Close anyway?</p>
      <div class="mt-5 flex justify-end gap-3">
        <button
          @click="showUnsavedModal = false"
          class="rounded-xl bg-gray-100 px-4 py-2 text-sm font-medium text-gray-700 hover:bg-gray-200"
        >
          Keep editing
        </button>
        <button
          @click="confirmCloseEditor"
          class="rounded-xl bg-purple-600 px-4 py-2 text-sm font-medium text-white hover:bg-purple-700"
        >
          Close anyway
        </button>
      </div>
    </div>
  </div>
</div>
</template>

<style scoped>
.app-shell {
  position: fixed;
  inset: 0;
  overflow: hidden;
  background:
    radial-gradient(circle at 75% 15%, #ede9fe 0, transparent 40%),
    radial-gradient(circle at 30% 90%, #e0f2fe 0, transparent 45%),
    #f8fafc;
}

.glass {
  background: rgba(255, 255, 255, 0.75);
  backdrop-filter: blur(14px);
  border: 1px solid rgba(255, 255, 255, 0.9);
  box-shadow: 0 8px 24px rgba(79, 70, 229, 0.09);
}

.primary-btn {
  color: white;
  background: linear-gradient(135deg, #4f46e5, #9333ea);
  box-shadow: 0 8px 20px rgba(99, 102, 241, 0.3);
  transition: transform 0.2s, box-shadow 0.2s;
}
.primary-btn:hover { transform: translateY(-2px); box-shadow: 0 12px 26px rgba(99, 102, 241, 0.4); }
.primary-btn:active { transform: scale(0.96); }

/* ---------- Folder Carousel ---------- */
.folder-zone {
  position: absolute;
  top: 0;
  bottom: 0;
  left: 0;
  width: 270px;
  z-index: 20;
  transition: width 0.45s ease;
}
.folder-zone.closed { width: 90px; pointer-events: none; }
.folder-zone.closed .menu-btn { pointer-events: auto; }

.hub { position: absolute; left: 48px; top: 50%; }

.folder-slot {
  position: absolute;
  left: 0;
  top: 0;
  width: 140px;
  height: 72px;
  transition: transform 0.45s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.3s, visibility 0.45s;
}

.folder-card {
  display: flex;
  align-items: center;
  gap: 8px;
  width: 100%;
  height: 100%;
  padding: 0 14px;
  border-radius: 20px;
  background: rgba(255, 255, 255, 0.85);
  border: 1px solid white;
  box-shadow: 0 10px 25px rgba(15, 23, 42, 0.08);
  font-size: 14px;
  font-weight: 600;
  color: #475569;
  cursor: pointer;
  transition: transform 0.2s, background 0.3s, color 0.3s;
}
.folder-card:hover { transform: scale(1.06); }
.folder-card.active {
  color: white;
  background: linear-gradient(135deg, #4f46e5, #9333ea);
  box-shadow: 0 14px 30px rgba(99, 102, 241, 0.35);
}
.folder-count { font-size: 11px; opacity: 0.65; }

.folder-delete {
  position: absolute;
  top: -8px;
  right: -8px;
  width: 24px;
  height: 24px;
  border-radius: 50%;
  background: white;
  color: #f43f5e;
  box-shadow: 0 3px 10px rgba(15, 23, 42, 0.18);
  cursor: pointer;
}

.menu-btn {
  position: absolute;
  left: 20px;
  top: 50%;
  z-index: 5;
  width: 42px;
  height: 42px;
  margin-top: -21px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 3px;
  border-radius: 50%;
  background: #0f172a;
  box-shadow: 0 6px 16px rgba(15, 23, 42, 0.22);
  cursor: pointer;
  transition: transform 0.25s;
}
.menu-btn:hover { transform: scale(1.1); }
.menu-btn span { width: 16px; height: 2px; border-radius: 2px; background: white; }

/* ---------- Card Arch ---------- */
.stage-wrap {
  position: absolute;
  top: 0;
  right: 0;
  bottom: 0;
  left: 270px;
  display: flex;
  flex-direction: column;
  transition: left 0.45s ease;
}
.stage-wrap.wide { left: 0; }

.stage-title { padding: 84px 0 0; text-align: center; }

.stage {
  position: relative;
  flex: 1;
  margin-top: 24px;
  overflow: hidden;
  isolation: isolate; /* The card's z-index will not cover the pop-up window. */
  cursor: grab;
  touch-action: none;
  user-select: none;
}
.stage.dragging { cursor: grabbing; }

.stage-message {
  position: absolute;
  top: 30%;
  width: 100%;
  text-align: center;
  color: #94a3b8;
}

.note-card {
  position: absolute;
  left: 50%;
  top: 16px;
  width: 200px;
  height: 285px;
  transform-origin: top center;
  transition: transform 0.5s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.3s, visibility 0.5s;
}
.stage.dragging .note-card { transition: none; }

.note-inner {
  display: flex;
  flex-direction: column;
  gap: 12px;
  width: 100%;
  height: 100%;
  padding: 18px;
  overflow: hidden;
  border-radius: 28px;
  border: 1px solid rgba(255, 255, 255, 0.9);
  background-color: white;
  background-size: cover;
  background-position: center;
  box-shadow: 0 18px 40px rgba(30, 27, 75, 0.15);
  transition: translate 0.25s, box-shadow 0.25s;
}
.note-card:hover .note-inner { translate: 0 -10px; box-shadow: 0 28px 50px rgba(30, 27, 75, 0.22); }

.tone-0 .note-inner { background-image: linear-gradient(160deg, #eef2ff, #fff 65%); }
.tone-1 .note-inner { background-image: linear-gradient(160deg, #fdf2f8, #fff 65%); }
.tone-2 .note-inner { background-image: linear-gradient(160deg, #ecfeff, #fff 65%); }
.tone-3 .note-inner { background-image: linear-gradient(160deg, #fffbeb, #fff 65%); }
.tone-4 .note-inner { background-image: linear-gradient(160deg, #ecfdf5, #fff 65%); }

.note-card.center .note-inner {
  color: white;
  background-image: linear-gradient(150deg, #4f46e5, #9333ea 60%, #ec4899);
  box-shadow: 0 28px 60px rgba(99, 102, 241, 0.4);
}
.note-card.covered .note-inner { color: white; }

.note-preview { font-size: 13px; line-height: 1.6; opacity: 0.7; overflow-wrap: anywhere; }
.star-btn { font-size: 18px; cursor: pointer; transition: transform 0.2s; }
.star-btn:hover { transform: scale(1.3); }

.pager {
  position: absolute;
  bottom: 20px;
  left: 50%;
  z-index: 10;
  translate: -50% 0;
  display: flex;
  align-items: center;
  gap: 14px;
  padding: 6px 10px;
  border-radius: 999px;
  font-size: 13px;
  white-space: nowrap;
}
.pager button { width: 32px; height: 32px; border-radius: 50%; font-size: 20px; cursor: pointer; }
.pager button:hover { background: #eef2ff; }

/* ---------- Drag-to-sort ---------- */
.note-card.lifted { opacity: 0.35 !important; }
.note-card.drop-target .note-inner { outline: 3px dashed #6366f1; outline-offset: 4px; }
.folder-card.drop-target { transform: scale(1.14); outline: 3px dashed #6366f1; outline-offset: 3px; }

.drag-ghost {
  position: fixed;
  z-index: 35;
  width: 180px;
  padding: 14px 16px;
  border-radius: 18px;
  color: white;
  background: linear-gradient(135deg, #4f46e5, #9333ea);
  box-shadow: 0 20px 40px rgba(79, 70, 229, 0.4);
  pointer-events: none;
  translate: -50% 16px;
  rotate: -3deg;
}

.toast {
  position: fixed;
  left: 50%;
  bottom: 78px;
  z-index: 60;
  translate: -50% 0;
  padding: 10px 20px;
  border-radius: 999px;
  background: #0f172a;
  color: white;
  font-size: 13px;
  white-space: nowrap;
}

/* ---------- Editor ---------- */
.chip {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 7px 12px;
  border-radius: 999px;
  background: #f1f5f9;
  font-size: 12px;
  font-weight: 500;
  color: #475569;
  cursor: pointer;
  white-space: nowrap;
}
.chip:hover { background: #e2e8f0; }
.chip-amber { background: #fffbeb; color: #b45309; }

.tool {
  min-width: 32px;
  height: 32px;
  padding: 0 8px;
  border-radius: 10px;
  font-size: 12px;
  font-weight: 600;
  cursor: pointer;
}
.tool:hover { background: #eef2ff; color: #4338ca; }

.rich-editor:empty::before {
  content: attr(data-placeholder);
  color: #cbd5e1;
  pointer-events: none;
}
.rich-editor :deep(ul) {
  list-style-type: disc;
  list-style-position: inside;
  margin: 0.5rem 0;
}

/* ---------- Animation ---------- */
.fade-enter-active, .fade-leave-active { transition: opacity 0.3s; }
.fade-enter-from, .fade-leave-to { opacity: 0; }

.pop-enter-active, .pop-leave-active { transition: opacity 0.25s, transform 0.25s; }
.pop-enter-from, .pop-leave-to { opacity: 0; transform: scale(0.96); }

@media (max-width: 700px) {
  .stage-wrap, .stage-wrap.wide { left: 0; }
}
</style>
