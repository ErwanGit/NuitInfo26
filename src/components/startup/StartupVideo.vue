<template>
  <div class="video-wrapper">
    <video ref="videoPlayer" autoplay playsinline class="fullscreen-video" @ended="onVideoEnded">
      <source src="../../assets/StartupVideo.mp4" />
    </video>
  </div>
</template>

<script setup lang="ts">
const emit = defineEmits(['videoFinished'])

const onVideoEnded = () => {
  emit('videoFinished')
}

window.addEventListener('keydown', (event) => {
  if (event.key === 's') emit('videoFinished')
})
</script>

<style scoped>
.video-wrapper {
  position: fixed;
  inset: 0;
  width: 100vw;
  height: 100vh;
  overflow: hidden;
  background: #000;
  z-index: 9999;
}

.fullscreen-video {
  width: 100%;
  height: 100%;
  object-fit: cover;
}
</style>
