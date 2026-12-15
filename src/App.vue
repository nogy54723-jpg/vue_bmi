<script setup>
import { ref } from 'vue'

const weight = ref('')
const height = ref('')
const bmi = ref(null)

function calculate() {
  const w = Number(weight.value)
  const hCm = Number(height.value)

  if (!w || !hCm) {
    bmi.value = null
    return
  }

  const hM = hCm / 100
  bmi.value = (w / (hM * hM)).toFixed(2)
  console.log(bmi.value)
}
</script>

<template>
  <h1>โปรแกรมคำนวณ BMI</h1>
  กรุณาป้อนน้ำหนัก
  <input type="text" v-model="weight">
  <br>
  กรุณาป้อนส่วนสูง
  <input type="text" v-model="height"><br>
  <button @click="calculate">คำนวณ</button>
  <h1 v-if="bmi !== null">{{ bmi }}</h1>
</template>