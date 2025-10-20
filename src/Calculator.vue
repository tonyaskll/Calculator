
<template>
  <div class="calculator">
    <div class="display">{{ display }}</div>
    <div class="buttons">
      <span>
        <button @click="reset">C</button>
        <button @click="setOperator('/')">/</button>
        <button @click="setOperator('*')">*</button>
        <button @click="setOperator('-')">-</button>
      </span>
      
      <span>
        <button @click="inputDigit('7')">7</button>
        <button @click="inputDigit('8')">8</button>
        <button @click="inputDigit('9')">9</button>
        <button @click="setOperator('+')">+</button>
      </span>

      <span>
        <button @click="inputDigit('4')">4</button>
        <button @click="inputDigit('5')">5</button>
        <button @click="inputDigit('6')">6</button>
        <button @click="equally">=</button>
      </span>

      <span>
        <button @click="inputDigit('1')">1</button>
        <button @click="inputDigit('2')">2</button>
        <button @click="inputDigit('3')">3</button>
        <button @click="inputDigit('0')">0</button>
      </span>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

const display = ref<string>('0');
const firstOperand = ref<string>('');
const operator = ref<string | null>(null);

function Error() {
  display.value = 'ошибка🚩'
  firstOperand.value = ''
  operator.value = null
}

function reset() {
  display.value = '0'
  firstOperand.value = ''
  operator.value = null
}

function equally() {
  if (operator.value !== null) {
    calculate()
  }
}

function inputDigit(digit: string) {
  if (display.value === '0' || display.value === 'Error') {
    display.value = digit
  } else {
    display.value += digit
  }
}

function setOperator(op: string) {
  if (display.value === 'Error') return

  if (operator.value !== null) {
    calculate()
  }

  firstOperand.value = display.value
  operator.value = op
  display.value = '0'
}

function calculate() {
  if (operator.value === null || firstOperand.value === '' || display.value === 'Error') return

  const a = parseFloat(firstOperand.value)
  const b = parseFloat(display.value)

  if (isNaN(a) || isNaN(b)) {
    Error()
    return
  }

  let result: number

  switch (operator.value) {
    case '+': result = a + b; break
    case '-': result = a - b; break
    case '*': result = a * b; break
    case '/':
      if (b === 0) {
        Error()
        return
      }
      result = a / b
      break
    default:
      Error()
      return
  }

  display.value = String(result)
  firstOperand.value = ''
  operator.value = null
}
</script>

<style scoped>
.calculator {
  width: 300px;
  font-family: Arial, sans-serif;
  background: linear-gradient(135deg, #f7a6e3ff, #aad4f7ff);
  padding: 20px;
  border-radius: 15px;
  box-shadow: 0 10px 20px rgba(0, 0, 0, 0.2);
  
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
}

.display {
  background: #000;
  color: white;
  padding: 20px;
  font-size: 1.8rem;
  text-align: right;
  border-radius: 8px;
  margin-bottom: 10px;
  border: 2px solid #FF69B4;
  
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
  min-height: 60px;
  display: flex;
  align-items: center;
  justify-content: flex-end;
  word-break: break-all;
}

.buttons {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 8px;
}

.buttons span {
  display: contents;
}

.buttons button {
  padding: 16px;
  font-size: 1.3rem;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  background: linear-gradient(135deg, #FFB6C1, #FF69B4);
  color: #333;
  font-weight: bold;
  transition: all 0.2s ease;
  border: 1px solid #FF1493;
}


.buttons span:first-child button {
  background: linear-gradient(135deg, #FF1493, #C71585);
  color: white;
  border: 1px solid #8B008B;
  box-shadow: 0 2px 4px rgba(139, 0, 0, 0.3);
}

.buttons button:hover {
  background: linear-gradient(135deg, #FF69B4, #FF1493);
  color: white;
  transform: translateY(-2px);
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
}


.buttons span:first-child button:hover {
  background: linear-gradient(135deg, #DC143C, #8B0000);
  transform: translateY(-2px);
  box-shadow: 0 4px 8px rgba(139, 0, 0, 0.5);
}

.buttons button:active {
  transform: translateY(0);
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.2);
}
</style>
