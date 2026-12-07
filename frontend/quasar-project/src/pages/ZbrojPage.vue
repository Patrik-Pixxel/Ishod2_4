<template>
  <q-page padding>
    <q-input v-model="broj1" label="Unesi 1. broj" />
    <q-input v-model="broj2" label="Unesi 2. broj" />
    <q-btn color="white" text-color="black" label="Zbroji" @click="zbroj" />
  </q-page>
</template>

<script setup>
//
import { ref } from 'vue'

const broj1 = ref('')
const broj2 = ref('')

function click(){

  console.log(broj1.value + broj2.value)
}

</script>
