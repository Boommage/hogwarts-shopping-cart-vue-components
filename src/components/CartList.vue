<template>
    <div>
        <CartListItem v-for="cartItem in cartItems" 
        :key="cartItem.id"
        :item="cartItem"
        @item-remove="$emit('item-remove', $event)"
        @quantity-update="$emit('quantity-update', $event)"
        >
        <!-- Observe that in this case, the $event is the id of the CartListItem -->
        </CartListItem>
    </div>
</template>

<script setup>
import CartListItem from './CartListItem.vue';

defineProps(['cartItems'])
defineEmits(['item-remove', 'quantity-update'])
</script>

<style scoped>

</style>