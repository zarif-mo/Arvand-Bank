<script setup lang="ts">
import { RouterView, useRouter } from 'vue-router'
import Sidebar from './components/sidebar/Sidebar.vue';
import { computed, watchEffect } from 'vue';
import { useSidebarStore } from './stores/sidebar';

const { showText } = useSidebarStore()
const router = useRouter()

const canShowText = computed(() => showText().value)

const displaySidebar = computed(() => !router.currentRoute.value.meta?.noSidebar)

const startOffsetClass = computed(() => {
  if (!displaySidebar.value) return 'start-0'
  if (canShowText.value) return 'start-250px'
  return 'start-100px'
})
</script>

<template>
  <div class="flex h-full">
    <Sidebar v-if="displaySidebar" class="shrink-0" />
    <div class="grow min-w-0 absolute flex flex-col s-full" :class="startOffsetClass">
      <RouterView />
    </div>
  </div>
</template>