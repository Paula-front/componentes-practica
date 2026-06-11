<template>
  <div class="padre">
    <h2>Componente Padre</h2>

    <ComponenteHijo
      v-if="mostrarHijo"
      :mensaje="mensajePadre"
      @respuestaHijo="recibirRespuesta"
    />

    <p v-if="respuesta">
      <strong>Respuesta del hijo:</strong>
      {{ respuesta }}
    </p>

    <button @click="actualizarMensaje">
      Actualizar mensaje
    </button>

    <button @click="mostrarHijo = !mostrarHijo">
      Mostrar/Ocultar Hijo
    </button>
  </div>
</template>

<script>
import ComponenteHijo from './Hijo.vue'

export default {
  name: 'ComponentePadre',

  components: {
    ComponenteHijo
  },

  data() {
    return {
      mensajePadre: 'Hola desde el componente padre',
      respuesta: '',
      mostrarHijo: true
    }
  },

  methods: {
    recibirRespuesta(mensaje) {
      this.respuesta = mensaje
    },

    actualizarMensaje() {
      this.mensajePadre = 'Mensaje actualizado desde el padre'
    }
  },

  mounted() {
    console.log('Hook mounted ejecutado')
  },

  updated() {
    console.log('Hook updated ejecutado')
  },

  beforeUnmount() {
    console.log('Hook beforeUnmount ejecutado')
  }
}
</script>

<style scoped>
.padre {
  border: 2px solid #333;
  padding: 20px;
  margin: 20px;
}
</style>