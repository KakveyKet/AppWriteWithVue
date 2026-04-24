<template>
  <div>
    <Product />
  </div>
</template>

<script>
import Category from './components/Category.vue';
import Login from './components/Login.vue';
import Product from './components/Product.vue';
  export default {
    name: 'App',
    components: {
      Category,
      Login,
      Product
    }
  }
</script>

<style lang="sass" scoped>

</style>