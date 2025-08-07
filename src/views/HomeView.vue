<template>
  <div class="home">
    <h1>Welcome to the Home Page</h1>
    <MyName /> <!-- Add your name component here -->
  </div>
</template>

<script lang="ts">
import { defineComponent } from 'vue'
import MyName from '@/components/MyName.vue' // Or RivanPatel.vue if not renamed

export default defineComponent({
  name: 'HomeView',
  components: {
    MyName
  }
})
</script>
