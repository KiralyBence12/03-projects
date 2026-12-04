<script setup>
import GuitarImage from './GuitarImage.vue';
import GuitarDescription from './GuitarDescription.vue'
import GuitarTitle from './GuitarTitle.vue'
import GuitarPrice from './GuitarPrice.vue'
import GuitarRating from './GuitarRating.vue'

defineProps({
  guitar: {
    type: Object,
    required: true
  }
})

</script>

<template>
  <div>
    <div class="left-column">
      <GuitarImage :title="guitar.title" />
    </div>
    <div class="left-column">
      <GuitarTitle :title="guitar.title" />
      <GuitarDescription :description="guitar.description" />
      <GuitarPrice :price="guitar.price" />
      <GuitarRating :rating="guitar.rating" />
    </div>
  </div>
</template>

<style scoped></style>
