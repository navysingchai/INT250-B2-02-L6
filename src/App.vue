<script setup>
import NavBar from './components/NavBar.vue';
import Feature from './components/Feature.vue';
import Creation from './components/Creation.vue';
import Footer from './components/Footer.vue';
import { menuItems as mockMenuItems } from './mocks';
import { ref } from 'vue';

const menuItems = ref(mockMenuItems);
</script>

<template>
    <NavBar :menu-items="menuItems" />
    <Feature />
    <Creation />
    <Footer :menu-items="menuItems" />
</template>

<style scoped></style>