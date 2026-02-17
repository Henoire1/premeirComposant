<template>
  <div class="carte {{ className }}">
    <div class="carte-text" :style="cardStyle">
       <h1>{{ props.title }}</h1>
        <p>{{ props.date }}</p>
    </div>
   <div class="Carte-btn-img">
     <img :src="props.image" alt="" />
     <button @click="quantity++">{{ quantity }} +</button>
   </div>
  </div>
</template>

<script setup>
import {computed} from 'vue'
import {ref} from 'vue'
 const props = defineProps({
   title : "Business Card",
   image: String,
   date: '25 Apr 2030'
})
const cardClass = computed(() => {
  return {
    'card-default': props.variant === 'default',
    'card-primary': props.variant === 'primary',
    'card-secondary': props.variant === 'secondary',
  };
});

 const quantity = ref(0)
</script>
<style>
h1{
  font-size: 30px;
}
h1 , p{
  padding-left: 10px;
  flex-wrap: wrap;
}
img{
  width: 30px;
  height: 30px;
  border-radius: 100%;
  font-size: 4px;
  cursor: pointer;
}
.carte{
  border: 1px solid black;
    width: 188px;
    height: 177px;
    display: flex;
    flex-direction: column;
    border-radius: 8px;
    overflow: hidden;
    box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
    font-family: Arial, sans-serif;
    transition: transform 0.3s ease, box-shadow 0.3s ease;
    background-color: white;
}
button{
  background: #000;
  color: aliceblue;
  cursor: pointer;
}
.carte button{
  text-align: center;
   border: none;
    width: 30px;
  height: 30px;
  border-radius: 100%;
}
.carte .Carte-btn-img{
  align-items: center;
  display:flex;
 gap: 2px;
 padding-right: 10px;
  justify-content:flex-end;
}
.card-default {
  background-color: #fff;
  color: #000;
}

.card-primary {
  background-color: #007bff;
  color: #fff;
}

.card-secondary {
  background-color: #6c757d;
  color: #fff;
}
</style>
