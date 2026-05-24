<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'

const display = ref('')
const historico = ref([])

/* 🔊 Som gerado pelo navegador */
const ctx = new (window.AudioContext || window.webkitAudioContext)()
function tocarSom() {
  const osc = ctx.createOscillator()
  const gain = ctx.createGain()
  osc.connect(gain)
  gain.connect(ctx.destination)
  osc.frequency.value = 600
  osc.type = 'sine'
  gain.gain.value = 0.05
  osc.start()
  osc.stop(ctx.currentTime + 0.05)
}

function adicionar(valor) {
  tocarSom()
  display.value += valor
}

function limpar() {
  tocarSom()
  display.value = ''
}

function apagar() {
  tocarSom()
  display.value = display.value.slice(0, -1)
}

function calcular() {
  try {
    tocarSom()
    const exp = display.value
      .replace(/√/g, 'Math.sqrt')
      .replace(/\^/g, '**')
      .replace(/π/g, 'Math.PI')
      .replace(/sen/g, 'Math.sin')
      .replace(/cos/g, 'Math.cos')
      .replace(/tan/g, 'Math.tan')
      .replace(/log/g, 'Math.log10')

    const resultado = eval(exp)
    historico.value.unshift(`${display.value} = ${resultado}`)
    display.value = resultado.toString()
  } catch {
    display.value = 'Erro'
  }
}

/* ⌨️ Suporte ao teclado */
function teclado(e) {
  const k = e.key

  if (!isNaN(k) || "+-*/().".includes(k)) {
    adicionar(k)
  }
  else if (k === 'Enter') calcular()
  else if (k === 'Backspace') apagar()
  else if (k === 'Escape') limpar()
  else if (k === '^') adicionar('^')
  else if (k === '%') adicionar('%')
}

onMounted(() => window.addEventListener('keydown', teclado))
onBeforeUnmount(() => window.removeEventListener('keydown', teclado))
</script>

<template>
  <div id="app">
    <div class="calculadora">
      <h1>Calculadora</h1>

      <input class="display" v-model="display" readonly />

      <div class="botoes">
        <button @click="limpar">C</button>
        <button @click="apagar">⌫</button>
        <button @click="adicionar('(')">(</button>
        <button @click="adicionar(')')">)</button>

        <button @click="adicionar('7')">7</button>
        <button @click="adicionar('8')">8</button>
        <button @click="adicionar('9')">9</button>
        <button class="op" @click="adicionar('/')">÷</button>

        <button @click="adicionar('4')">4</button>
        <button @click="adicionar('5')">5</button>
        <button @click="adicionar('6')">6</button>
        <button class="op" @click="adicionar('*')">×</button>

        <button @click="adicionar('1')">1</button>
        <button @click="adicionar('2')">2</button>
        <button @click="adicionar('3')">3</button>
        <button class="op" @click="adicionar('-')">−</button>

        <button @click="adicionar('0')">0</button>
        <button @click="adicionar('.')">.</button>
        <button class="igual" @click="calcular">=</button>
        <button class="op" @click="adicionar('+')">+</button>

        <button @click="adicionar('√(')">√</button>
        <button @click="adicionar('^')">xʸ</button>
        <button @click="adicionar('%')">%</button>
        <button @click="adicionar('π')">π</button>

        <button @click="adicionar('sen(')">sen</button>
        <button @click="adicionar('cos(')">cos</button>
        <button @click="adicionar('tan(')">tan</button>
        <button @click="adicionar('log(')">log</button>
      </div>

      <div class="historico" v-if="historico.length">
        <h3>Histórico</h3>
        <ul>
          <li v-for="(item, i) in historico" :key="i">{{ item }}</li>
        </ul>
      </div>
    </div>
  </div>
</template>

<style>
* { box-sizing: border-box; }

body {
  margin: 0;
  font-family: 'Segoe UI', sans-serif;
  background: linear-gradient(135deg, #0b0b0f, #2a2a33);
}

#app {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 20px;
}

.calculadora {
  background: #1a1a22;
  padding: 55px;
  width: 560px;
  max-width: 95vw;
  border-radius: 26px;
  box-shadow: 0 40px 80px rgba(0,0,0,0.6);
  animation: surgir 0.4s ease;
}

@keyframes surgir {
  from { transform: scale(0.95); opacity: 0 }
  to { transform: scale(1); opacity: 1 }
}

h1 {
  text-align: center;
  margin-bottom: 30px;
  color: #f3f4f6;
  letter-spacing: 1px;
}

.display {
  width: 100%;
  padding: 22px;
  font-size: 28px;
  border-radius: 16px;
  border: none;
  margin-bottom: 30px;
  background: #0f0f14;
  color: #e5e7eb;
  text-align: right;
}

.botoes {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 16px;
}

button {
  padding: 18px;
  font-size: 18px;
  border-radius: 16px;
  border: none;
  cursor: pointer;
  background: #2a2a35;
  color: white;
  transition: all 0.15s ease;
}

button:hover { transform: translateY(-2px); background: #3a3a48; }
button:active { transform: scale(0.95); }

.op { background: #3b3b55; }
.op:hover { background: #4c4c77; }

.igual { background: #6366f1; font-weight: bold; }
.igual:hover { background: #7c82ff; }

.historico {
  margin-top: 35px;
  max-height: 170px;
  overflow-y: auto;
  background: #111118;
  padding: 18px;
  border-radius: 16px;
}

.historico h3 {
  margin: 0 0 12px 0;
  font-size: 14px;
  color: #9ca3af;
}

.historico li {
  font-size: 14px;
  padding: 5px 0;
  color: #d1d5db;
  border-bottom: 1px solid rgba(255,255,255,0.05);
}

@media (max-width: 480px) {
  .calculadora { padding: 28px; width: 100%; }
  button { padding: 14px; font-size: 16px; }
}
</style>