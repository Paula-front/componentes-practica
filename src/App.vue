<template>
  <div id="app">
    <h1>Actividad Componentes Vue</h1>
    <Padre />
  </div>
</template>

<script>
import Padre from './components/Padre.vue'

export default {
  name: 'App',
  components: {
    Padre
  }
}
</script>

<style>
body {
  font-family: Arial, sans-serif;
}
</style>