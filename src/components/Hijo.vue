<template>
  <div class="hijo">
    <h3>Componente Hijo</h3>

    <p>{{ mensaje }}</p>

    <button @click="enviarRespuesta">
      Enviar respuesta al padre
    </button>
  </div>
</template>

<script>
export default {
  name: 'ComponenteHijo',

  props: {
    mensaje: {
      type: String,
      required: true
    }
  },

  methods: {
    enviarRespuesta() {
      this.$emit(
        'respuestaHijo',
        'Hola padre, recibí tu mensaje correctamente.'
      )
    }
  },

  beforeUnmount() {
    console.log('Hook beforeUnmount ejecutado')
  }
}
</script>

<style scoped>
.hijo {
  border: 2px solid blue;
  padding: 15px;
  margin-top: 15px;
}
</style>