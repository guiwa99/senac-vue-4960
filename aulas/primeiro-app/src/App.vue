<template>
  <AppHeader :nome="primeiroNome" v-if="mostrarHeader"></AppHeader>


  <p v-show="mostrarNome">
    {{ primeiroNome }} {{ ultimoNome }}
  </p>

  <button v-if="tipoDeUsuario === 'admin'">Painel admin</button>
  <button v-else-if="tipoDeUsuario === 'marketing'">Painel marketing</button>
  <button v-else>Painel usuario</button>

  <div class="lista-item-tarefa" v-show="deveMostrarTarefas">
    <ItemTarefa 
      :tarefa="tarefa" 
      v-for="tarefa in tarefas" 
      v-bind:key="tarefa.id">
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
          imgUrl: 'https://assets.dio.me/qu2TID7AwGD9nYVIn1GXJUrzM0Yh30su9YV9Ri9Etlw/f:webp/q:80/L2FydGljbGVzL2NvdmVyL2EzMWIxMDY0LWRhN2YtNDhhMi05NTdjLTZjNzFmODM5ODg1MS5wbmc',
          completado: false
        },
        {
          id: 2,
          titulo: 'Ir na academia',
          descricao: 'Aumentar peso e repeticoes',
          imgUrl: 'https://26fit.com.br/_next/image?url=%2Fapi%2Fmedia%2Ffile%2F2023-01-09.jpg&w=3840&q=75',
          completado: true
        },
        {
          id: 3,
          titulo: 'Ir pra praia',
          descricao: 'Ver caminho e hospedagem',
          imgUrl: 'https://s2.glbimg.com/trx5QIr5nZRQFESWJKN8yRzmfWg=/top/e.glbimg.com/og/ed/f/original/2015/05/04/bem-viver-03.jpg',
          completado: false
        },
        {
          id: 4,
          titulo: 'Jogar GTA VI',
          descricao: 'Comprar play 5 e gta',
          imgUrl: 'https://cms-assets.xboxservices.com/assets/0d/59/0d59c81b-b4a9-4256-8f54-d7da377cd99a.jpg?n=GTA-VI_GLP-Page-Hero-1084_1920x1080_01.jpg',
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

.lista-item-tarefa {
  display: flex;
  flex-direction: column;
  align-items: center;
  row-gap: 10px;
  margin: 20px 0;
}

* {
  box-sizing: border-box;
}
</style>
