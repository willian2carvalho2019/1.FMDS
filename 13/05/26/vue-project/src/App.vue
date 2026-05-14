 
 <script setup></script>

<template>
  <h2>You did it!</h2>
  <p> Seja Bem Vindo {{ nameRef }}</p>
  <!-- @ = v-on serve para lidar com eventos do DOM-->
   <button @click="save">Salvar</button>
   <font color="color"></font>
</template>
<script setup> 
  import {ref} from 'vue';



  //variável javascript
  //let name = 'Willian';
  //name = prompt('Digite seu nome:')
  //const nameRef = ref('Willian');
  //console.log(name);
  //console.log(nameRef.value);
  //entendendo reatividade com ref do vuejs

const save = () => {window.alert('Salvo com Sucesso!');
}

<style scoped></style>
*//*