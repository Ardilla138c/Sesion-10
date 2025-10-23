<template>
  <div class="contenedor">
    <h1> Pendientes  de Ardilla </h1>

    <input v-model="nuevaTarea" placeholder="Escribe una tarea..." />
    <button @click="agregarTarea">Agregar</button>

    <ul>
      <li v-for="(tarea, index) in tareas" :key="index">
        {{ tarea }}
        <button @click="eliminarTarea(index)"> tarea  hecha </button>
      </li>
    </ul>
  </div>
</template>

<script>
import { ref } from "vue";

export default {
  setup() {
    const tareas = ref([]);
    const nuevaTarea = ref("");

    const agregarTarea = () => {
      if (nuevaTarea.value.trim() !== "") {
        tareas.value.push(nuevaTarea.value);
        nuevaTarea.value = "";
      }
    };

    const eliminarTarea = (index) => {
      tareas.value.splice(index, 1);
    };

    return { tareas, nuevaTarea, agregarTarea, eliminarTarea };
  },
};
</script>

<style>
.contenedor {
  text-align: center;
  margin-top: 50px;
}
ul {
  list-style: none;
  padding: 0;
}
button {
  margin-left: 10px;
}
</style>
