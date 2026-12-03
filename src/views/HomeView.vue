<script setup lang="ts">
import windowsXpBackgroundImage from '@/assets/window_xp_background.png'
import windowsXpLogo from '@/assets/windows_xp_icon.png'

import StartupVideo from '@/components/startup/StartupVideo.vue'
import Welcome from '@/components/startup/Welcome.vue'
import DesktopWindows from '@/components/common/DesktopWindows.vue'
import { onMounted, onUnmounted, ref } from 'vue'

const started = ref(false)
const isFinished = ref(false)
const clock = ref('')
let clockInterval: number | undefined

const updateClock = () => {
  clock.value = new Intl.DateTimeFormat(undefined, {
    hour: 'numeric',
    minute: '2-digit',
  }).format(new Date())
}

onMounted(() => {
  updateClock()
  clockInterval = window.setInterval(updateClock, 30_000)
})

onUnmounted(() => {
  if (clockInterval !== undefined) {
    window.clearInterval(clockInterval)
  }
})
</script>

<template>
  <main>
    <Transition name="fade" mode="out-in">
      <Welcome v-if="!started && !isFinished" @start="started = true" />
      <StartupVideo v-else-if="!isFinished" @videoFinished="isFinished = true" />
    </Transition>

    <DesktopWindows
      v-if="isFinished"
      :backgroundSrc="windowsXpBackgroundImage"
    >
      <template #bottomMenu>
        <div class="xp-taskbar">
          <div class="start-button">
            <img :src="windowsXpLogo" alt="" class="start-logo" />
            <span>start</span>
          </div>

          <div class="quick-launch">
            <span class="quick-launch-icon internet-icon" aria-hidden="true">e</span>
            <span class="quick-launch-icon folder-icon" aria-hidden="true"></span>
            <span class="quick-launch-icon media-icon" aria-hidden="true"></span>
          </div>

          <div class="taskbar-divider"></div>

          <div class="active-window">
            <span class="window-icon" aria-hidden="true"></span>
            <span>Desktop</span>
          </div>

          <div class="system-tray">
            <span class="tray-status" aria-hidden="true">
              <i></i><i></i><i></i>
            </span>
            <time>{{ clock }}</time>
          </div>
        </div>
      </template>
    </DesktopWindows>
  </main>
</template>

<style scoped>
.fade-leave-active {
  transition: opacity 1.5s ease;
}

.fade-leave-to {
  opacity: 0;
}

.xp-taskbar {
  display: flex;
  align-items: center;
  gap: 5px;
  width: 100%;
  height: 100%;
  color: #fff;
  font-family: Tahoma, 'Segoe UI', sans-serif;
  font-size: 12px;
  text-shadow: 1px 1px 1px #164277;
}

.start-button {
  display: flex;
  align-items: center;
  gap: 5px;
  align-self: stretch;
  width: 112px;
  flex: 0 0 112px;
  padding: 0 12px 0 8px;
  border: 1px solid #326c25;
  border-radius: 0 14px 14px 0;
  background: linear-gradient(180deg, #72d45b 0%, #39a52b 48%, #16800e 100%);
  box-shadow: inset 0 1px 1px #c2f4a8, 1px 0 3px #174b91;
  color: #fff;
  font-size: 19px;
  font-style: italic;
  font-weight: bold;
}

.start-logo {
  width: 24px;
  height: 24px;
  object-fit: contain;
}

.quick-launch {
  display: flex;
  align-items: center;
  gap: 7px;
  height: 70%;
  padding: 0 8px;
  border-left: 1px solid #174b8d;
  border-right: 1px solid #77a9e3;
}

.quick-launch-icon {
  position: relative;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 20px;
  height: 20px;
  border: 1px solid rgba(255, 255, 255, 0.8);
  border-radius: 4px;
  box-shadow: 0 1px 2px #123b70;
}

.internet-icon {
  color: #fff;
  background: radial-gradient(circle at 35% 30%, #9de8ff, #1682d3 55%, #07529b);
  font-family: Georgia, serif;
  font-size: 18px;
  font-style: italic;
  font-weight: bold;
}

.folder-icon {
  background: linear-gradient(160deg, #fff47a 0 34%, #e8a82c 35% 72%, #bd7015 73%);
}

.media-icon {
  border-radius: 50%;
  background: conic-gradient(#63d8ff, #1765d1, #58df9b, #63d8ff);
}

.taskbar-divider {
  width: 1px;
  height: 70%;
  background: #174b8d;
  box-shadow: 1px 0 #77a9e3;
}

.active-window {
  display: flex;
  align-items: center;
  gap: 7px;
  min-width: 90px;
  max-width: 220px;
  height: 72%;
  flex: 1;
  padding: 0 10px;
  overflow: hidden;
  border: 1px solid #174b8d;
  border-radius: 3px;
  background: linear-gradient(180deg, #174d9b, #276ac2);
  box-shadow: inset 1px 1px 2px rgba(0, 0, 0, 0.35);
  white-space: nowrap;
}

.window-icon {
  width: 13px;
  height: 13px;
  flex: 0 0 13px;
  border: 1px solid #fff;
  background: linear-gradient(135deg, #e84d42 0 48%, #f6d84b 49% 100%);
}

.system-tray {
  display: flex;
  align-items: center;
  justify-content: space-around;
  align-self: stretch;
  min-width: 100px;
  margin-left: auto;
  padding: 0 8px;
  border-left: 1px solid #174b8d;
  background: linear-gradient(180deg, #1687d1, #0872bb);
}

.tray-status {
  display: flex;
  align-items: center;
  gap: 3px;
}

.tray-status i {
  display: block;
  width: 6px;
  height: 6px;
  border: 1px solid rgba(255, 255, 255, 0.8);
  border-radius: 50%;
  background: #d7edff;
  box-shadow: 0 0 3px #fff;
}

.system-tray time {
  font-size: 11px;
  white-space: nowrap;
}

@media (max-width: 480px) {
  .quick-launch {
    display: none;
  }

  .start-button {
    width: 96px;
    flex-basis: 96px;
  }

  .system-tray {
    min-width: 74px;
    padding: 0 4px;
  }
}
</style>
