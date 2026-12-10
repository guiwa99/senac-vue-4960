<template>
  <AppHeader nome="Douglas" v-if="mostrarHeader"></AppHeader>

  <p v-show="mostrarNome">
    {{ primeiroNome }} {{ ultimoNome }}
  </p>

  <button v-if="tipoDeUsuario === 'admin'">Painel admin</button>
  <button v-else-if="tipoDeUsuario === 'marketing'">Painel marketing</button>
  <button v-else>Painel usuario</button>

  <div v-show="deveMostrarTarefas">
    <div v-for="(tarefa, indice) in tarefas" v-bind:key="indice">
      <span>{{ indice }} - {{ tarefa }}</span>
    </div>
  </div>

  <button v-on:click="exibirAlert">Exibir alert</button>
  <button v-on:click="exibirAlertComNome('Guilherme')">Exibir alert com nome</button>
  <button v-on:click="toggleTarefas">Exibir tarefas</button>
  <button v-on:click="somarContador">Contador</button>

  <p>
    {{ numero }}
  </p>

  <AppFooter></AppFooter>
</template>

<script>
import AppHeader from './components/AppHeader.vue';
import AppFooter from './components/AppFooter.vue';

export default {
  name: 'App',
  components: {
    AppHeader,
    AppFooter
  },
  methods: {
    exibirAlert() {
      alert('Olá mundo')
    },

    exibirAlertComNome(nome) {
      alert(`Olá ${nome}`)
    },

    toggleTarefas() {
      this.deveMostrarTarefas = !this.deveMostrarTarefas
    },

    somarContador() {
      this.numero++
    }
  },
  data() {
    return {
      numero: 0,

      mostrarHeader: true,
      mostrarNome: true,
      primeiroNome: 'Guilherme',
      ultimoNome: 'Walter',

      tipoDeUsuario: 'admin',

      deveMostrarTarefas: false,
      tarefas: [
        'Estudar mais vue',
        'Revisar django',
        'Descansar e jogar',
        'Pedalar no interior'
      ]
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
