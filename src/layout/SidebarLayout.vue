<!-- frontend/src/layouts/SidebarLayout.vue -->
<template>
    <v-layout>
        <!-- Sidebar -->
        <Sidebar />

        <!-- Main content -->
        <v-main>
            <router-view />
        </v-main>
    </v-layout>
</template>

<script setup>
import Sidebar from '@/components/layout/Sidebar.vue'
</script>