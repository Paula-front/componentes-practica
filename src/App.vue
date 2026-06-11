<template>
  <div id="app">
    <h1>Actividad Componentes Vue</h1>
    <ComponentePadre />
  </div>
</template>

<script>
import ComponentePadre from './components/Padre.vue'

export default {
  name: 'App',
  components: {
    ComponentePadre
  }
}
</script>

<style>
body {
  font-family: Arial, sans-serif;
}

#app {
  text-align: center;
  margin-top: 20px;
}
</style>