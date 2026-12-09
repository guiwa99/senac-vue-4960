<template>
  <AppHeader v-if="mostrarHeader"></AppHeader>

  <p v-show="mostrarNome">
    {{ primeiroNome }} {{ ultimoNome }}
  </p>

  <button v-if="tipoDeUsuario === 'admin'">Painel admin</button>
  <button v-else-if="tipoDeUsuario === 'marketing'">Painel marketing</button>
  <button v-else>Painel usuario</button>

  <img alt="Vue logo" src="./assets/logo.png">
  <HelloWorld msg="Welcome to Your Vue.js App"/>

  <AppFooter></AppFooter>
</template>

<script>
import AppHeader from './components/AppHeader.vue';
import AppFooter from './components/AppFooter.vue';
import HelloWorld from './components/HelloWorld.vue';

export default {
  name: 'App',
  components: {
    HelloWorld,
    AppHeader,
    AppFooter
  },
  data() {
    return {
      mostrarHeader: true,
      mostrarNome: true,
      primeiroNome: 'Guilherme',
      ultimoNome: 'Walter',

      tipoDeUsuario: ''
    }
  }
}
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
}
</style>
