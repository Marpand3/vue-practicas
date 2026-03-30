<template>
  <div>
    <h1>Formulario de Automóvil</h1>

    <form @submit.prevent="guardarAuto">
      
      <input type="text" placeholder="Marca" v-model="auto.marca" required />
      <br><br>

      <input type="text" placeholder="Modelo" v-model="auto.modelo" required />
      <br><br>

      <input type="number" placeholder="Año" v-model="auto.anio" min="1900" required />
      <br><br>

      <input type="text" placeholder="Color" v-model="auto.color" required />
      <br><br>

      <input type="number" step="0.01" placeholder="Precio" v-model="auto.precio" required />
      <br><br>

      <button type="submit">Guardar</button>
      <button type="button" @click="limpiarFormulario">Limpiar</button>
    </form>

    <hr>

    <h2>Vista previa:</h2>
    <p>Marca: {{ auto.marca }}</p>
    <p>Modelo: {{ auto.modelo }}</p>
    <p>Año: {{ auto.anio }}</p>
    <p>Color: {{ auto.color }}</p>
    <p>Precio: {{ auto.precio }}</p>

  </div>
</template>

<script>
export default {
  data() {
    return {
      auto: {
        marca: "",
        modelo: "",
        anio: "",
        color: "",
        precio: ""
      }
    }
  },
  methods: {
    guardarAuto() {
      console.log(this.auto);
    },
    limpiarFormulario() {
      this.auto = {
        marca: "",
        modelo: "",
        anio: "",
        color: "",
        precio: ""
      };
    }
  }
}
</script>

<style>
input {
  display: block;
  margin: 5px;
}
</style>