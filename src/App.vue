<script setup>
import { reactive } from 'vue';
import Header from './components/Header.vue';
import Calculator from './components/Calculator.vue';
import Result from './components/Result.vue';

const estado = reactive({
  num1: 0,
  num2: 0,
  operacao: 'add'
});

const getResultado = () => {
  const { num1, num2, operacao } = estado;
  
  if (num1 === '' || num2 === '') return '';

  const n1 = parseFloat(num1);
  const n2 = parseFloat(num2);

  if (isNaN(n1) || isNaN(n2)) return '';

  switch (operacao) {
    case 'add':
      return n1 + n2;
    case 'subtract':
      return n1 - n2;
    case 'multiply':
      return n1 * n2;
    case 'divide':
      return n2 !== 0 ? n1 / n2 : 'Divisão por zero';
    default:
      return 0;
  }
};
</script>

<template>
  <div class="app-container">
    <div class="calculator-wrapper">
      <Header />
      <Calculator 
        :num1="estado.num1"
        :num2="estado.num2"
        :operacao="estado.operacao"
        :change-num1="(evento) => estado.num1 = evento.target.value"
        :change-num2="(evento) => estado.num2 = evento.target.value"
        :change-operacao="(evento) => estado.operacao = evento.target.value"
      />
      <Result :resultado="getResultado()" />
    </div>
  </div>
</template>

<style>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600;800&display=swap');

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: 'Inter', sans-serif;
}

body {
  background: linear-gradient(135deg, #0f2027, #203a43, #2c5364);
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
}

.app-container {
  width: 100%;
  padding: 20px;
  display: flex;
  justify-content: center;
}

.calculator-wrapper {
  background: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(20px);
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 24px;
  padding: 3rem;
  box-shadow: 0 20px 50px rgba(0, 0, 0, 0.3);
  width: 100%;
  max-width: 550px;
}
</style>
