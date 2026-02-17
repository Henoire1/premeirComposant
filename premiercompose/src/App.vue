<script setup>
import Card from './components/Card.vue'

const img = "/src/assets/orange.png"
</script>

<template>
 <Card :image="img" :bgColor="r"/>
</template>

<style scoped>
.orange-deg{
  background: linear-gradient(rgb(232, 186, 100) , rgb(218, 94, 94) , rgb(215, 116, 215) ,);
}


</style>
