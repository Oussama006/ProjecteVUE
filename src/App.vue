
<script setup>
import { ref, computed } from 'vue'

const drawer = ref(false)
const view = ref('list')

const notes = ref(JSON.parse(localStorage.getItem('notes') || '[]'))

const newNote = ref({ title: '', desc: '', done: false})

const editIndex = ref(null)
const showDialog = ref(false)

const order = ref('La antigua a la nueva')

const orderedNotes = computed(() =>
  order.value === 'La nueva a la antigua'
    ? [...notes.value].slice().reverse()
    : notes.value
)

function guardarLocal(){
  localStorage.setItem('notes', JSON.stringify(notes.value))
}

function AfegirNota() {
  if (newNote.value.title.trim() === '') {
    alert('El título no puede estar vacío')
    return
  }
  notes.value.push({ ...newNote.value })
  guardarLocal()
  newNote.value = { title: '', desc: '', done: false }
  view.value = 'list'
}

function editNote(index) {
  editIndex.value = index
  newNote.value = { ...notes.value[index]}
  showDialog.value = true
}

function deleteNote(index){
  if(confirm('Estás seguro de eliminar esta nota?')){
    notes.value.splice(index, 1)
    guardarLocal()
  }
}

function guardarCanvi(){
  if(newNote.value.title.trim() === ''){
    alert('El título no puede estar vacío')
    return
  }
  notes.value[editIndex.value] = { ...newNote.value }
  guardarLocal()
  showDialog.value = false
  editIndex.value = null
  newNote.value = { title: '', desc: '', done: false }
}

</script>

<template>
  <v-app>
    <v-app-bar color="primary" dark>
      <v-app-bar-nav-icon @click="drawer = !drawer" />
      <v-toolbar-title>Gestión de Notas</v-toolbar-title>
    </v-app-bar>

    <v-navigation-drawer v-model="drawer" temporary>
      <v-list>
        <v-list-item @click="view='list'">
          <v-list-item-title>Ver notas</v-list-item-title>
        </v-list-item>
        <v-list-item @click="view='create'">
          <v-list-item-title>Crear nota</v-list-item-title>
        </v-list-item>
      </v-list>
    </v-navigation-drawer>

    <v-main>
      <v-container>
        <div v-if="view==='list'">
          <h2>Lista de notas</h2>

          <v-select v-model="order"
          :items="['La antigua a la nueva', 'La nueva a la antigua']"
          label="Ordenar por"
          class="mb-4"
          />

          <v-data-table
            :items="orderedNotes"
            :headers="[
              { title: 'Título', key: 'title' },
              { title: 'Descripción', key: 'desc' },
              { title: 'Estado', key: 'done' },
              { title: 'Acciones', key: 'actions' }
            ]"
            disable-sort
            hide-default-footer
          >
            <template #item.done="{ item }">
              {{ item.done ? 'Completada' : 'Pendiente' }}
            </template>

            <template #item.actions="{ index }">
              <v-btn icon="mdi-pencil" color="blue" size="small" @click="editNote(index)" />
              <v-btn icon="mdi-delete" color="red" size="small" @click="deleteNote(index)" />
            </template>
          </v-data-table>
        </div>

        <div v-else-if="view==='create'">
          <h2>Crear nueva nota</h2>
          <v-text-field v-model="newNote.title" label="Título" />
          <v-textarea v-model="newNote.desc" label="Descripción (opcional)" />
          <v-switch v-model="newNote.done" label="Completada" />
          <v-btn color="primary" @click="AfegirNota">Guardar</v-btn>
        </div>

        <v-dialog v-model="showDialog" max-width="500">
          <v-card>
            <v-card-title>Editar nota</v-card-title>
            <v-card-text>
              <v-text-field v-model="newNote.title" label="Título" />
              <v-textarea v-model="newNote.desc" label="Descripción (opcional)" />
              <v-switch v-model="newNote.done" label="Completada" />
            </v-card-text>
            <v-card-actions>
              <v-btn color="primary" @click="guardarCanvi">Guardar</v-btn>
              <v-btn color="grey" @click="showDialog=false">Cancelar</v-btn>
            </v-card-actions>
          </v-card>
        </v-dialog>
      </v-container>
    </v-main>
  </v-app>
</template>
