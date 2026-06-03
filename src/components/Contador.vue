<template>
  <div class="contador">
    <p class="valor">{{ contador }} / {{ limite }}</p>

    <div class="botoes">
      <button @click="decrementar" :disabled="contador <= 0">−</button>
      <button @click="resetar">Resetar</button>
      <button @click="incrementar">+</button>
    </div>

    <p class="aviso" v-if="atingiuLimite">⚠️ Limite atingido!</p>
  </div>
</template>

<script>
export default {
  name: 'Contador',
  props: {
    limite: {
      type: Number,
      default: 5
    }
  },
  emits: ['limite-atingido', 'contador-alterado'],
  data() {
    return {
      contador: 0,
      jaEmitiu: false
    }
  },
  computed: {
    atingiuLimite() {
      return this.contador >= this.limite
    }
  },
  methods: {
    incrementar() {
      this.contador++
      this.$emit('contador-alterado', this.contador)
      if (this.atingiuLimite && !this.jaEmitiu) {
        this.jaEmitiu = true
        this.$emit('limite-atingido', this.contador)
      }
    },
    decrementar() {
      if (this.contador > 0) {
        this.contador--
        this.jaEmitiu = false
        this.$emit('contador-alterado', this.contador)
      }
    },
    resetar() {
      this.contador = 0
      this.jaEmitiu = false
      this.$emit('contador-alterado', this.contador)
    }
  }
}
</script>

<style scoped>
.contador {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12px;
}

.valor {
  font-size: 2rem;
  font-weight: bold;
  color: #333;
}

.botoes {
  display: flex;
  gap: 8px;
}

button {
  padding: 8px 16px;
  border: 1px solid #ccc;
  border-radius: 6px;
  background: #fff;
  font-size: 1rem;
  cursor: pointer;
}

button:hover {
  background: #f0f0f0;
}

button:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}

.aviso {
  color: #c0392b;
  font-weight: bold;
  font-size: 0.9rem;
}
</style>