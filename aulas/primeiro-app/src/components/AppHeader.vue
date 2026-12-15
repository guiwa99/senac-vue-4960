<template>
    <header class="header">
        <h1>Nosso header</h1>
        <h2>Olá {{ nome }}</h2>
    </header>
</template>

<script>
export default {
  name: 'AppHeader',
  props: {
    nome: String
  }
}
</script>

<style scoped>
h1 {
    color: blue;
    font-size: 40px;
    margin: 0;
}

h2 {
    margin: 0;
}

.header {
    height: 80px;
    background-color: #000000;
}
</style>