<template>
    <div class="container">
        <p class="title">Weight (KG)</p>
        <p class="age">{{ age }}</p>
        <div class="btns">
            <button @click="decrement()">-</button>
            <button @click="increment()">+</button>
        </div>
    </div>
</template>
<script setup>
import {ref} from 'vue'
let age = ref(65)


var decrement = function(){
    if(age.value === 3){
        return
    }else{
        age.value--
        updateValue()
    }
}
var increment = function(){
    if(age.value === 450){
        return
    }else{
        age.value++
        updateValue()
    }
}
const emit = defineEmits(['value-updated'])
function updateValue(){
    emit('value-updated', age.value)
}
</script>
<style scoped>
    .container{
        display: flex;
        justify-content: center;
        align-items: center;
        flex-direction: column;
        background: #fff;
        width: 156px;
        height: 175px;
        border-radius: 12px;
    }
    .title{
        color: #081854;
        font-size: 17.6px;
    }
    .age{
        font-size: 57.39px;
        font-weight: bold;
        color: #6C63FF;
    }
    .btns{
        display: flex;
    }
    button {
        font-weight: bold;
        color: white;
        border-radius: 50%;
        font-size: 18px;
        cursor: pointer;
        width: 34px;
        height: 34px;
        border: none;
        background-color: #081854;
        display: flex;
        justify-content: center;
        align-items: center;
        margin: 15px;
    }
</style>