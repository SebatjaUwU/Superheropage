<template>
    <nav class="bg-primary p-4 text-2xl">
        <div class="flex items-center justify-between">
            <!-- Logo -->
            <a href="#" class="text-white font-bold text-xl">MyApp</a>

            <!-- Botón hamburguesa (solo en móviles) -->
            <button class="text-white md:hidden" @click="toggleMenu">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16" />
                </svg>
            </button>

            <!-- Links (desktop) -->
            <div class="hidden md:flex space-x-4">
                <a href="#" class="text-gray-300 hover:text-white">Sobre</a>
                <a href="#" class="text-gray-300 hover:text-white">Poderes</a>
                <a href="#" class="text-gray-300 hover:text-white">Enemigos</a>
                <a href="#" class="text-gray-300 hover:text-white">Contacto</a>
            </div>
        </div>

        <!-- Menú móvil -->
        <div v-if="isOpen" class="flex flex-col space-y-2 mt-4 md:hidden">
            <a href="#" class="text-gray-300 hover:text-white">Sobre</a>
            <a href="#" class="text-gray-300 hover:text-white">Poderes</a>
            <a href="#" class="text-gray-300 hover:text-white">Enemigos</a>
            <a href="#" class="text-gray-300 hover:text-white">Contacto</a>
        </div>
    </nav>
</template>

<script setup>
import { ref } from 'vue'

// estado reactivo para el menú
const isOpen = ref(false)

// función para alternar el menú
const toggleMenu = () => {
    isOpen.value = !isOpen.value
}
</script>

<style scoped>
/* Puedes añadir estilos adicionales si lo necesitas */
</style>
