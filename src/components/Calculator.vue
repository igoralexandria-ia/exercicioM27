<script setup>
const props = defineProps(['num1', 'num2', 'operacao', 'changeNum1', 'changeNum2', 'changeOperacao']);

const operacoes = [
  { valor: 'add', simbolo: '+' },
  { valor: 'subtract', simbolo: '-' },
  { valor: 'multiply', simbolo: '×' },
  { valor: 'divide', simbolo: '÷' }
];
</script>

<template>
  <div class="form-container">
    <input 
      type="number" 
      :value="props.num1" 
      @input="props.changeNum1"
      class="input-field"
      placeholder="Número 1"
    />
    
    <select :value="props.operacao" @change="props.changeOperacao" class="select-field">
      <option v-for="op in operacoes" :key="op.valor" :value="op.valor">
        {{ op.simbolo }}
      </option>
    </select>

    <input 
      type="number" 
      :value="props.num2" 
      @input="props.changeNum2"
      class="input-field"
      placeholder="Número 2"
    />
  </div>
</template>

<style scoped>
.form-container {
  display: flex;
  gap: 1rem;
  align-items: center;
  justify-content: center;
  margin-bottom: 2rem;
}

.input-field, .select-field {
  padding: 1rem;
  font-size: 1.2rem;
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 12px;
  background: rgba(255, 255, 255, 0.1);
  color: #fff;
  outline: none;
  transition: all 0.3s ease;
  width: 100%;
}

.input-field:focus, .select-field:focus {
  border-color: #00d2ff;
  box-shadow: 0 0 10px rgba(0, 210, 255, 0.5);
  background: rgba(255, 255, 255, 0.15);
}

.input-field::placeholder {
  color: rgba(255, 255, 255, 0.6);
}

.select-field {
  flex-shrink: 0;
  width: auto;
  cursor: pointer;
}

.select-field option {
  background: #2b2b2b;
  color: #fff;
}
</style>
