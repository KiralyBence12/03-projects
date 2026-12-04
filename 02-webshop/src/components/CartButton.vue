<script setup>
import { ref } from 'vue'

defineProps({
    guitar: {
        type: Object,
        required: true
    }
})

watch (count, () => {
    const minCount = 0
    const maxCount = props.guitar.stock
    if (count.value < minCount) {
        count.value = minCount
    } else if (count.value > maxCount) {
        count.value = maxCount
    }
})

const count = ref(0)

function handleDecreaseCountClick() {
    count.value -= 1
}
function handleIncreaseCountClick() {
    count.value += 1
}
</script>

<template>
    <div class="cart">
        <button @click="handleDecreaseCountClick()">-</button>
        <input v-model="count" type="text" name="" id="" />
        <button @click="handleIncreaseCountClick()">+</button>
        <button class="add-to-card" @click="handleCartButtonClick()">Add to cart</button>
    </div>
</template>

<style scoped>
button{
    padding: 0.25rem;
    background: var(--dark);
    color: var(--light);
}

input{
    width: 5ch;
    padding: 0.25rem;
}
</style>
