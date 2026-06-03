<template>
  <div class="saudacao">
    <strong>Olá, {{ nome }}! 👋</strong>
    <p>Bem-vindo(a) ao sistema.</p>
  </div>
</template>

<script>
export default {
  name: 'Saudacao',
  props: {
    nome: {
      type: String,
      required: true
    }
  }
}
</script>

<style scoped>
.saudacao {
  background: #eef2ff;
  border: 1px solid #c7d2fe;
  border-radius: 6px;
  padding: 14px 16px;
}

.saudacao strong {
  font-size: 1.1rem;
  color: #3730a3;
}

.saudacao p {
  margin-top: 4px;
  font-size: 0.85rem;
  color: #555;
}
</style>