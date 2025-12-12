<template>
    <div>
        <ListingAddress :listing="listing" />
    </div>
</template>
<script setup>
defineProps({ listing: Object });
import ListingAddress from "../../Components/ListingAddress.vue";
</script>
