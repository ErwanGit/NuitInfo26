<script setup lang="ts">
import StartupVideo from '@/components/startup/StartupVideo.vue'
import Welcome from '@/components/startup/Welcome.vue'
import { ref } from 'vue'

const started = ref(false)
</script>

<template>
  <main>
    <Transition name="fade" mode="out-in">
      <Welcome v-if="!started" @start="started = true" />
      <StartupVideo v-else />
    </Transition>
  </main>
</template>

<style scoped>
.fade-leave-active {
  transition: opacity 1.5s ease;
}

.fade-leave-to {
  opacity: 0;
}
</style>
