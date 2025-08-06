<template>
    <div class="container">
        <p>Gender</p>
        <div class="options">
            <p>Male</p>
            <div class="options__container">
                <div :class="clickCount % 2 === 0 ? 'male' : 'female'" @click="clickCount++"></div>
            </div>
            <p>Female</p>
        </div>
    </div>
</template>
<script setup>
import {ref} from 'vue'
let clickCount = ref(0)

</script>
<style scoped>
    .container{
        display: flex;
        justify-content: center;
        align-items: center;
        gap: 15px;
        flex-direction: column;
        background: #fff;
        width: 260px;
        height: 175px;
        border-radius: 12px;
    }
    p{
        color: #081854;
        font-size: 17.6px;
    }
    .options__container{
        border-radius: 63px;
        background-color: #F4F3FF;
        width: 135px;
        height: 41px;
    }
    .options{
        display: flex;
        align-items: center;
        gap: 5px;
    }
    .male{
        height: 41px;
        width: 41px;
        background-color: #6C63FF;
        border-radius: 50%;
        transform: translateX(0px);
        transition: .5s cubic-bezier(1,-0.76,.8,.87);
    }
    .female{
        height: 41px;
        width: 41px;
        background-color: #6C63FF;
        border-radius: 50%;
        transform: translateX(93px);
        transition: .5s cubic-bezier(1,-0.76,.8,.87);
    }
    </style>