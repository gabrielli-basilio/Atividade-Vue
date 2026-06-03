<template>
  <div id="app">
    <h1>Atividade Vue.js</h1>

    <section>
      <h2>1. Saudação Personalizada</h2>
      <input v-model="nomeUsuario" placeholder="Digite seu nome..." />
      <Saudacao :nome="nomeUsuario" v-if="nomeUsuario" />
    </section>

    <section>
      <h2>2. Contador com Evento</h2>
      <Contador :limite="5" @limite-atingido="aoAtingirLimite" @contador-alterado="valorAtual = $event" />
      <p>Valor atual recebido pelo pai: <strong>{{ valorAtual }}</strong></p>
      <p class="alerta" v-if="mensagemLimite">{{ mensagemLimite }}</p>
    </section>
  </div>
</template>

<script>
import Saudacao from './components/Saudacao.vue'
import Contador from './components/Contador.vue'

export default {
  name: 'App',
  components: { Saudacao, Contador },
  data() {
    return {
      nomeUsuario: '',
      valorAtual: 0,
      mensagemLimite: ''
    }
  },
  methods: {
    aoAtingirLimite(valor) {
      this.mensagemLimite = `Limite atingido com valor: ${valor}`
    }
  }
}
</script>

<style>
* { box-sizing: border-box; margin: 0; padding: 0; }

body {
  font-family: Arial, sans-serif;
  background: #f5f5f5;
  padding: 30px;
  color: #333;
}

#app {
  max-width: 500px;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  gap: 30px;
}

h1 {
  font-size: 1.6rem;
  color: #333;
  text-align: center;
}

section {
  background: #fff;
  border: 1px solid #ddd;
  border-radius: 8px;
  padding: 20px;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

h2 {
  font-size: 1rem;
  color: #555;
  border-bottom: 1px solid #eee;
  padding-bottom: 8px;
}

input {
  padding: 8px 12px;
  border: 1px solid #ccc;
  border-radius: 6px;
  font-size: 1rem;
  outline: none;
}

input:focus {
  border-color: #666;
}

p { font-size: 0.95rem; }

.alerta {
  color: #c0392b;
  font-weight: bold;
}
</style>