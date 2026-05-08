<template>
    <div>
        <h1>Xin chào Inertia Vue</h1>
        <p>{{ message }}</p>
    </div>
</template>

<script setup>
defineProps({
    message: String
});
</script>