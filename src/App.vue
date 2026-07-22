<script>
import ProductDisplay from './components/ProductDisplay.vue'

export default {
  name: 'App',
  components: {
    ProductDisplay
  }
}
</script> 

<template>
  <div class="app" id="app">
    <ProductDisplay/>
  </div>
</template>

<style>
html, body {
  width: 100%;
  height: 100%;
  padding: 0; 
  margin: 0;
 
}



</style>
