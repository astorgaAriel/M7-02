<template>
  <div id="app">
    <ApiExample />
  </div>
</template>

<script>
import ApiExample from './components/ApiExample.vue'

export default {
  name: 'App',
  components: {
    ApiExample
  }
}
</script>

<style>
#app {
  font-family: Arial, sans-serif;
  text-align: center;
  margin-top: 20px;
}
</style>