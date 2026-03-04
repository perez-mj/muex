<!-- src/components/common/Sidebar.vue -->
<template>
  <v-navigation-drawer v-model="drawer" :rail="rail" permanent @click="rail = false">
    <v-list>
      <v-list-item :prepend-avatar="app.logo" :title="app.name">
        <template v-slot:append>
          <v-btn icon="mdi-chevron-left" variant="text" @click.stop="rail = !rail"></v-btn>
        </template>
      </v-list-item>
    </v-list>

    <v-divider></v-divider>

    <v-list nav density="compact">
        <v-list-subheader v-if="!rail" title="MAIN" class="menu-subheader" />
        
        <v-list-item
          v-for="item in mainMenu"
          :title="item.title"
          :to="item.to"
          :prepend-icon="item.icon"
          active-color="primary"
        >
          <template v-if="item.badge" v-slot:append>
            <v-badge :content="item.badge" color="error" inline />
          </template>
          
          <!-- Tooltip for rail mode -->
          <v-tooltip v-if="rail" activator="parent" location="right">
            <span>{{ item.title }}</span>
            <span v-if="item.badge" class="ml-1">({{ item.badge }})</span>
          </v-tooltip>
        </v-list-item>


        <v-list-subheader v-if="!rail" title="PREFERENCES"/>
        
        <v-list-item
          v-for="item in preferencesMenu"
          :title="item.title"
          :to="item.to"
          :prepend-icon="item.icon"
          active-color="primary"
        >
          <template v-if="item.badge" v-slot:append>
            <v-badge :content="item.badge" color="error" inline />
          </template>
          
          <!-- Tooltip for rail mode -->
          <v-tooltip v-if="rail" activator="parent" location="right">
            <span>{{ item.title }}</span>
            <span v-if="item.badge" class="ml-1">({{ item.badge }})</span>
          </v-tooltip>
        </v-list-item>
      </v-list>
  </v-navigation-drawer>
</template>
<script setup>
import { ref } from 'vue'

const drawer = ref(true)
const rail = ref(true)

const app = {
  name: 'Muex',
  logo: 'https://cdn.vuetifyjs.com/images/logos/vuetify-logo-light.png',
}

const mainMenu = ref([
  { 
    title: 'Home', 
    to: '/', 
    icon: 'mdi-home',
    badge: 5,
  },
  { 
    title: 'About', 
    to: '/about', 
    icon: 'mdi-information',
  },
])

const preferencesMenu = ref([
  { 
    title: 'Settings', 
    to: '/settings', 
    icon: 'mdi-cog',
  },
])

</script>