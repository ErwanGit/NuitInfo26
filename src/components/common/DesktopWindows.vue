<script setup lang="ts">

const props = defineProps<{
    backgroundSrc: string
}>()


</script>

<template>
    <div>
        <div
            class="desktop-windows"
            :style="{ backgroundImage: `url(${props.backgroundSrc})` }"
        >
            <slot
                name="desktopWindows"               
            />
        </div>
        
        
        <div class="bottom-menu">
            <slot 
                name="bottomMenu"
                class="bottom-menu"
            >
                <div>
                    Bottom Menu Placeholder
                </div>
            </slot>
        </div>
    </div>
</template>

<style>
    .desktop-windows {
      position: fixed;
      top: 0;
      right: 0;
      left: 0;
      height: 100%;
      background-size: cover;
      background-position: center;
      background-repeat: no-repeat;
    }

    .bottom-menu {
      position: fixed;
      left: 0;
      bottom: 0;
      width: 100%;
      height: 6vh;
      min-height: 40px;
      max-height: 48px;
      padding: 3px 4px;
      box-sizing: border-box;
      background: linear-gradient(180deg, #2875db 0%, #3988e5 12%, #1760c1 100%);
      box-shadow: inset 0 1px 1px rgba(255, 255, 255, 0.55), 0 -1px 3px rgba(0, 0, 0, 0.35);
      display: flex;
      align-items: stretch;
      justify-content: stretch;
      z-index: 1000;
    }
</style>