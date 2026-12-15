<template>
  <AppHeader :nome="primeiroNome" v-if="mostrarHeader"></AppHeader>


  <p v-show="mostrarNome">
    {{ primeiroNome }} {{ ultimoNome }}
  </p>

  <button v-if="tipoDeUsuario === 'admin'">Painel admin</button>
  <button v-else-if="tipoDeUsuario === 'marketing'">Painel marketing</button>
  <button v-else>Painel usuario</button>

  <div v-show="deveMostrarTarefas">
    <ItemTarefa :indice="indice" :tarefa="tarefa" v-for="(tarefa, indice) in tarefas" v-bind:key="tarefa.id">
    </ItemTarefa>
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
import ItemTarefa from './components/ItemTarefa.vue';

export default {
  name: 'App',
  components: {
    AppHeader,
    AppFooter,
    ItemTarefa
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
        {
          id: 1,
          titulo: 'Estudar django e vue',
          descricao: 'Focar durante as férias',
          imgUrl: '',
          completado: false
        },
        {
          id: 2,
          titulo: 'Ir na academia',
          descricao: 'Aumentar peso e repeticoes',
          imgUrl: '',
          completado: true
        },
        {
          id: 3,
          titulo: 'Ir pra praia',
          descricao: 'Ver caminho e hospedagem',
          imgUrl: '',
          completado: false
        },
        {
          id: 4,
          titulo: 'Jogar GTA VI',
          descricao: 'Comprar play 5 e gta',
          imgUrl: '',
          completado: true
        }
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
