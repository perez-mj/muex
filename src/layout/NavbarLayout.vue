<!-- frontend/src/layouts/AdminLayout.vue -->
<template>
  <v-layout>
    <!-- Navbar -->
    <Navbar />

    <!-- Main content -->
    <v-main>
      <router-view />
    </v-main>
  </v-layout>
</template>

<script setup>
import Navbar from '@/components/layout/Navbar.vue'
</script>