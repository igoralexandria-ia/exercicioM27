<script setup>
const props = defineProps(['resultado']);
</script>

<template>
  <div class="result-container" v-if="props.resultado !== ''">
    <span class="label">Resultado:</span>
    <span 
      class="value" 
      :class="{ 'error': props.resultado === 'Divisão por zero', 'negative': typeof props.resultado === 'number' && props.resultado < 0 }"
    >
      {{ props.resultado }}
    </span>
  </div>
  <div class="result-container" v-else>
    <span class="label">Aguardando valores...</span>
  </div>
</template>

<style scoped>
.result-container {
  text-align: center;
  padding: 2rem;
  background: rgba(255, 255, 255, 0.05);
  border-radius: 16px;
  box-shadow: inset 0 0 10px rgba(0,0,0,0.2);
  min-height: 120px;
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.label {
  font-size: 1.2rem;
  color: rgba(255, 255, 255, 0.7);
  display: block;
  margin-bottom: 0.5rem;
}

.value {
  font-size: 3rem;
  font-weight: 800;
  color: #00d2ff;
  transition: color 0.3s ease;
}

.value.error {
  color: #ff4757;
  font-size: 2rem;
}

.value.negative {
  color: #ffa502;
}
</style>
