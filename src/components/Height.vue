<template>
    <div class="container">
        <p class="title">Height (CM)</p>
        <p class="height">{{ height }}</p>
        <input @input="update2Value" v-model="height" class="slider" min="50" max="300" step="1" type="range">
        <div class="cm">
            <p>50cm</p>
            <p>300cm</p>
        </div>
    </div>
</template>
<script setup>
import {ref} from 'vue'
let height = ref(170)
const emit = defineEmits(['value-updated'])
function update2Value(){
    emit('value-updated', height.value)
}
</script>
<style scoped>
    .container{
        background: #fff;
        border-radius: 12px;
        height: 175px;
        width: 260px;
        display: flex;
        justify-content: center;
        align-items: center;
        flex-direction: column;
        gap: 7px;
    }
    .cm{
        font-size: 13px;
        width: 80%;
        margin: 10px;
        display: flex;
        justify-content: space-between;
    }
    .title{
        color: #081854;
        font-size: 17.6px;
    }
    .height{
        font-size: 57.39px;
        font-weight: bold;
        color: #6C63FF;
    }
    .slider {
        -webkit-appearance: none;
        width: 80%;
        height: 3px;
        border-radius: 5px;  
        background: #ccc;
        outline: none;
        -webkit-transition: .2s;
        transition: opacity .2s;
    }

    .slider::-webkit-slider-thumb {
        -webkit-appearance: none;
        appearance: none;
        width: 25px;
        height: 25px;
        border-radius: 50%; 
        background: #6C63FF;
        cursor: pointer;
    }

    .slider::-moz-range-thumb {
        width: 25px;
        height: 25px;
        border-radius: 50%;
        background: #6C63FF;
        cursor: pointer;
    }
</style>