<template>
  <div>
    <h1>{{ mensaje }}</h1>
  </div>
</template>

<script>
export default {
  data() {
    return {
      mensaje: "Probando cambios en tiempo real"
    }
  }
}
</script>

<style>
h1 {
  color: blue;
}
</style>