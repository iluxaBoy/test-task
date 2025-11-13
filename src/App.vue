<script setup lang="ts">
import { ref } from 'vue'

interface Coordinates {
  x: number
  y: number
}

const defaultPoint = {
  x: 0,
  y: 0,
}
const cash = ref<Coordinates>(defaultPoint)

const chosenPoint = ref<Coordinates>(defaultPoint)

const pointClicked = (e: MouseEvent) => {
  cash.value = { ...chosenPoint.value }
  chosenPoint.value = {
    x: e.offsetX,
    y: e.offsetY,
  }
}

const undo = () => {
  const temporeryCash = { ...chosenPoint.value }
  chosenPoint.value = cash.value || defaultPoint
  cash.value = temporeryCash
}

const remove = () => {
  cash.value = { ...chosenPoint.value }
  chosenPoint.value = defaultPoint
}
</script>

<template>
  <div>
    <p>Point: {{ chosenPoint.x }} - {{ chosenPoint.y }}</p>
    <button @click="undo">Undo</button>
    <button @click="remove">Remove</button>
    <div @click="pointClicked" class="point-click-area"></div>
  </div>
</template>

<style >
*{
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
.point-click-area {
  height: 100vh;
  background-color: black;
}
</style>
