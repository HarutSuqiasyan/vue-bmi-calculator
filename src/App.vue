<template>
    <h1>BMI CALCULATOR</h1>
    <div class="app__container">
        <Age />
        <Height @value-updated="updateHeight" />
        <Weight @value-updated="updateWeight" />
        <Gender />
    </div>
    <p :class="category === 'Skinny' ? 'skinny' : category === 'Underweight'? 'underweight': category === 'Normal' ? 'normal': category === 'Overweight' ? 'overweight': category === 'Obese' ? 'obese': ''">{{ bmi }}</p>
    <p class="category">Your category is: {{ category }}</p>
</template>

<script setup>
import Age from './components/Age.vue'
import Weight from './components/Weight.vue'
import Height from './components/Height.vue'
import Gender from './components/Gender.vue'
import { ref, watch } from 'vue'

let weight = ref(65)
let height = ref(170)
let bmi = ref(22.49)
let category = ref('Normal')

function updateWeight(newVal) {
  weight.value = newVal
}

function updateHeight(newVal) {
  height.value = newVal
}

watch([weight, height], ([w, h]) => {
  if (w && h) {
    let heightInMeters = h / 100
    bmi.value = (w / (heightInMeters * heightInMeters)).toFixed(2)

    if (bmi.value < 10) category.value = "Skinny"
    else if (bmi.value < 18.5) category.value = 'Underweight'
    else if (bmi.value < 25) category.value = 'Normal'
    else if (bmi.value < 30) category.value = 'Overweight'
    else category.value = 'Obese'
  } else {
    bmi.value = null
    category.value = ''
  }
})
</script>


<style>
@import url('https://fonts.googleapis.com/css2?family=Montserrat:ital,wght@0,100..900;1,100..900&family=Nabla&family=Open+Sans:ital,wght@0,300..800;1,300..800&family=Roboto:ital,wght@0,100..900;1,100..900&display=swap');
*{
    margin: 0;
    padding: 0;
}
.app__container{
    display: flex;
    justify-content: center;
    gap: 15px;
    flex-wrap:wrap
}
body{
    background-color: #e3e3e3;
    font-family: "Open Sans", sans-serif;
}
h1{
    color: #081854;
    text-align: center;
    margin: 20px;
}
.value{
    color: #081854;
    text-align: center;
    margin: 20px;
}
.skinny, .underweight, .normal, .overweight, .obese{
    margin-top: 20px;
    text-align: center;
    font-size: 40px;
    font-weight: bolder;
    color: #ff1010;
}
.underweight{
    color: #60a5fa
}
.normal{
    color: #22c55e
}
.overweight{
    color: #f97316
}
.obese{
    color:#ff1010
}
.category{
    margin-top: 20px;
    text-align: center;
}
</style>
