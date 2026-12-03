<script setup lang="ts">
defineEmits<{
  start: []
}>()
</script>

<template>
  <main class="retro-device">
    <div class="screen-bezel">
      <div class="speaker-bar">
        <span></span><span></span><span></span><span></span><span></span>
      </div>

      <div class="lcd-screen">
        <header class="status-bar">
          <div class="signal">
            <span class="bar b1"></span>
            <span class="bar b2"></span>
            <span class="bar b3"></span>
            <span class="bar b4"></span>
          </div>
          <span class="carrier">SYS-98</span>
          <div class="battery">
            <div class="battery-level"></div>
          </div>
        </header>

        <section class="content">
          <div class="pixel-badge">★ PRÊT ★</div>
          <h1 class="title">Démarrez l'expérience</h1>
          <p class="subtitle">Appuyez sur START pour lancer la session</p>
        </section>

        <footer class="action-area">
          <button type="button" class="btn-retro" @click="$emit('start')">
            <span class="blink">▶</span> JE DÉMARRE
          </button>
        </footer>

        <div class="scanlines"></div>
      </div>

      <div class="brand-logo">MINI-TEL 3000</div>
    </div>
  </main>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Press+Start+2P&family=VT323&display=swap');

/* Conteneur plein écran façon coque plastique rétro */
.retro-device {
  position: fixed;
  inset: 0;
  background-color: #2b2d38;
  background-image: radial-gradient(#383b4a 1px, transparent 1px);
  background-size: 16px 16px;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 1rem;
  font-family: 'VT323', monospace;
  user-select: none;
}

/* Bordure grise du mini-téléphone */
.screen-bezel {
  width: 100%;
  max-width: 380px;
  height: 100%;
  max-height: 640px;
  background: #c4c7ce;
  border-radius: 28px 28px 44px 28px;
  padding: 1.25rem 1.25rem 1.5rem;
  box-shadow:
    inset 0 4px 6px rgba(255, 255, 255, 0.7),
    inset 0 -6px 10px rgba(0, 0, 0, 0.25),
    0 20px 40px rgba(0, 0, 0, 0.6);
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  border: 4px solid #8e929c;
}

/* Fentes du haut-parleur */
.speaker-bar {
  display: flex;
  justify-content: center;
  gap: 8px;
  margin-bottom: 0.75rem;
}

.speaker-bar span {
  width: 18px;
  height: 4px;
  background: #4b4e57;
  border-radius: 2px;
  box-shadow: inset 0 1px 2px rgba(0, 0, 0, 0.6);
}

/* Écran LCD vert rétro */
.lcd-screen {
  position: relative;
  flex: 1;
  background-color: #9bbc0f;
  border: 6px solid #303820;
  border-radius: 12px;
  box-shadow: inset 0 0 24px rgba(15, 56, 15, 0.45);
  padding: 1rem;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  color: #0f380f;
  overflow: hidden;
}

/* Barre d'état en haut de l'écran */
.status-bar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  border-bottom: 2px solid #0f380f;
  padding-bottom: 0.4rem;
  font-size: 1.2rem;
  font-weight: bold;
}

.signal {
  display: flex;
  align-items: flex-end;
  gap: 2px;
  height: 12px;
}

.signal .bar {
  width: 3px;
  background: #0f380f;
}
.b1 {
  height: 3px;
}
.b2 {
  height: 6px;
}
.b3 {
  height: 9px;
}
.b4 {
  height: 12px;
}

.battery {
  width: 22px;
  height: 11px;
  border: 2px solid #0f380f;
  padding: 1px;
  position: relative;
}
.battery::after {
  content: '';
  position: absolute;
  right: -4px;
  top: 2px;
  width: 2px;
  height: 5px;
  background: #0f380f;
}
.battery-level {
  width: 80%;
  height: 100%;
  background: #0f380f;
}

/* Contenu central */
.content {
  text-align: center;
  margin: auto 0;
  z-index: 2;
}

.pixel-badge {
  display: inline-block;
  background: #0f380f;
  color: #9bbc0f;
  padding: 0.25rem 0.6rem;
  font-size: 1.1rem;
  letter-spacing: 2px;
  margin-bottom: 1.25rem;
}

.title {
  font-family: 'Press Start 2P', monospace;
  font-size: 1.15rem;
  line-height: 1.5;
  margin: 0 0 1rem;
  text-transform: uppercase;
  text-shadow: 2px 2px 0px rgba(48, 98, 48, 0.35);
}

.subtitle {
  font-size: 1.35rem;
  line-height: 1.2;
  margin: 0;
  color: #306230;
}

/* Bouton pixelisé */
.action-area {
  z-index: 2;
  padding-top: 0.5rem;
}

.btn-retro {
  width: 100%;
  padding: 0.9rem 1rem;
  font-family: 'Press Start 2P', monospace;
  font-size: 0.85rem;
  color: #9bbc0f;
  background-color: #0f380f;
  border: 3px solid #0f380f;
  box-shadow: 4px 4px 0px #306230;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.6rem;
  transition:
    transform 0.08s ease,
    box-shadow 0.08s ease;
}

.btn-retro:hover {
  background-color: #306230;
  color: #9bbc0f;
}

.btn-retro:active {
  transform: translate(3px, 3px);
  box-shadow: 1px 1px 0px #306230;
}

/* Clignotement du curseur */
.blink {
  animation: blinker 1s steps(2, start) infinite;
}

@keyframes blinker {
  to {
    visibility: hidden;
  }
}

/* Effet trame d'écran rétro */
.scanlines {
  position: absolute;
  inset: 0;
  background: linear-gradient(rgba(18, 16, 16, 0) 50%, rgba(15, 56, 15, 0.12) 50%);
  background-size: 100% 4px;
  pointer-events: none;
  z-index: 1;
}

/* Signature sous l'écran */
.brand-logo {
  text-align: center;
  margin-top: 0.85rem;
  font-family: 'Press Start 2P', monospace;
  font-size: 0.65rem;
  color: #555863;
  letter-spacing: 2px;
}
</style>
