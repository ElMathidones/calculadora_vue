<script setup>
import { computed, ref } from 'vue'

const numero1 = ref(0)
const numero2 = ref(0)
const operacao = ref('+')

const resultado = computed(() => {
  const n1 = Number(numero1.value)
  const n2 = Number(numero2.value)

  switch (operacao.value) {
    case '+':
      return n1 + n2
    case '-':
      return n1 - n2
    case '*':
      return n1 * n2
    case '/':
      return n2 !== 0 ? (n1 / n2).toFixed(2) : 'Não é possível dividir por zero'
    default:
      return 0
  }
})
</script>

<template>
  <main class="pagina">
    <section class="card">
      <div class="topo">
        <h1>Calculadora Aritmética</h1>
        <p class="subtitulo">Digite os valores e escolha a operação</p>
      </div>

      <div class="formulario">
        <div class="campo">
          <label for="numero1">Primeiro número</label>
          <input
            id="numero1"
            v-model="numero1"
            type="number"
            placeholder="Digite o primeiro número"
          />
        </div>

        <div class="campo">
          <label for="operacao">Operação</label>
          <select id="operacao" v-model="operacao">
            <option value="+">Soma (+)</option>
            <option value="-">Subtração (-)</option>
            <option value="*">Multiplicação (*)</option>
            <option value="/">Divisão (/)</option>
          </select>
        </div>

        <div class="campo">
          <label for="numero2">Segundo número</label>
          <input
            id="numero2"
            v-model="numero2"
            type="number"
            placeholder="Digite o segundo número"
          />
        </div>
      </div>

      <div class="resultado">
        <span>Resultado</span>
        <Transition name="fade-slide" mode="out-in">
          <strong :key="`${resultado}`">{{ resultado }}</strong>
        </Transition>
      </div>
    </section>
  </main>
</template>

<style scoped>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

:global(html),
:global(body),
:global(#app) {
  width: 100%;
  min-height: 100%;
  margin: 0;
  padding: 0;
}

:global(body) {
  min-height: 100vh;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

.pagina {
  min-height: 100vh;
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 24px;
  background:
    radial-gradient(circle at top, rgba(255, 255, 255, 0.08), transparent 35%),
    linear-gradient(135deg, #000000 0%, #1f1f1f 45%, #4b4b4b 100%);
}

.card {
  width: 100%;
  max-width: 480px;
  padding: 32px;
  border-radius: 24px;
  background: rgba(255, 255, 255, 0.08);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  border: 1px solid rgba(255, 255, 255, 0.12);
  box-shadow:
    0 20px 60px rgba(0, 0, 0, 0.45),
    inset 0 1px 0 rgba(255, 255, 255, 0.08);
  color: #ffffff;
  animation: aparecer 0.7s ease;
}

.topo {
  text-align: center;
  margin-bottom: 28px;
}

h1 {
  font-size: 2rem;
  line-height: 1.2;
  margin-bottom: 8px;
}

.subtitulo {
  color: #d7d7d7;
  font-size: 0.98rem;
}

.formulario {
  display: flex;
  flex-direction: column;
  gap: 18px;
}

.campo {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

label {
  font-size: 0.95rem;
  color: #f1f1f1;
}

input,
select {
  width: 100%;
  padding: 14px 16px;
  border-radius: 14px;
  border: 1px solid rgba(255, 255, 255, 0.14);
  outline: none;
  background: rgba(255, 255, 255, 0.09);
  color: #ffffff;
  font-size: 1rem;
  transition:
    transform 0.2s ease,
    border-color 0.2s ease,
    box-shadow 0.2s ease,
    background 0.2s ease;
}

input::placeholder {
  color: #cfcfcf;
}

input:focus,
select:focus {
  transform: translateY(-1px);
  border-color: rgba(255, 255, 255, 0.4);
  box-shadow: 0 0 0 4px rgba(255, 255, 255, 0.08);
  background: rgba(255, 255, 255, 0.12);
}

select option {
  color: #000;
}

.resultado {
  margin-top: 28px;
  padding: 22px 18px;
  border-radius: 18px;
  background: linear-gradient(135deg, rgba(20, 20, 20, 0.95), rgba(65, 65, 65, 0.9));
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 10px;
  border: 1px solid rgba(255, 255, 255, 0.08);
  overflow: hidden;
}

.resultado span {
  font-size: 0.95rem;
  color: #d9d9d9;
}

.resultado strong {
  font-size: 2rem;
  text-align: center;
  word-break: break-word;
}

.fade-slide-enter-active,
.fade-slide-leave-active {
  transition: all 0.28s ease;
}

.fade-slide-enter-from {
  opacity: 0;
  transform: translateY(8px);
}

.fade-slide-leave-to {
  opacity: 0;
  transform: translateY(-8px);
}

@keyframes aparecer {
  from {
    opacity: 0;
    transform: translateY(18px) scale(0.98);
  }
  to {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}

@media (max-width: 768px) {
  .pagina {
    padding: 18px;
  }

  .card {
    max-width: 100%;
    padding: 24px 18px;
    border-radius: 20px;
  }

  h1 {
    font-size: 1.7rem;
  }

  .subtitulo {
    font-size: 0.92rem;
  }

  input,
  select {
    padding: 13px 14px;
    font-size: 0.98rem;
  }

  .resultado {
    margin-top: 24px;
    padding: 18px 14px;
  }

  .resultado strong {
    font-size: 1.7rem;
  }
}

@media (max-width: 480px) {
  .pagina {
    padding: 14px;
  }

  .card {
    padding: 20px 14px;
    border-radius: 18px;
  }

  h1 {
    font-size: 1.45rem;
  }

  .subtitulo {
    font-size: 0.88rem;
  }

  label {
    font-size: 0.9rem;
  }

  input,
  select {
    padding: 12px;
    font-size: 0.95rem;
    border-radius: 12px;
  }

  .resultado strong {
    font-size: 1.45rem;
  }
}
</style>
