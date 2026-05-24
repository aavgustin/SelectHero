<template>
  <q-page class="main-page flex flex-center column">

    <img
      :src="bgArt"
      class="baner"
      alt="baner igre"
    />

    <div class="title">
      ŽIVOTINJSKI MEMORY
    </div>

    <div class="title-dva">
      ODABERI TEŽINU
    </div>

    <q-btn
      label="LAGANO"
      class="menu-btn q-mb-lg"
      unelevated
      no-caps
      @click="startGame('easy')"
    />

    <q-btn
      label="TEŠKO"
      class="menu-btn"
      unelevated
      no-caps
      @click="startGame('hard')"
    />

  </q-page>
</template>

<script setup>
import { useRouter } from 'vue-router'
import bgArt from 'src/slike/bgart2.png'

const router = useRouter()

function startGame (mode) {
  router.push({ path: '/game', query: { mode } })
}
</script>

<style scoped>
.main-page {
  background: linear-gradient(#e9d6cb, #e8c8b0);
  padding: 24px;
}

.baner {
  width: min(400px, 90vw);
  height: auto;
  object-fit: contain;
  margin-bottom: 0;
}

.title {
  font-family: system-ui, sans-serif;
  font-weight: 700;
  color: #2d3a4b;
  letter-spacing: 1px;
  text-align: center;

  font-size: clamp(32px, 6vw, 56px);
  padding-bottom: 30px;
}

.title-dva {
  font-family: system-ui, sans-serif;
  font-weight: 700;
  color: #2d3a4b;
  letter-spacing: 1px;
  text-align: center;

  font-size: clamp(18px, 6vw, 32px);
}

.menu-btn {
  width: min(500px, 90vw);
  height: clamp(75px, 10vw, 90px);

  font-family: system-ui, sans-serif;
  font-size: clamp(20px, 5vw, 32px);
  font-weight: 800;
  border-radius: 10px;

  color: #ffffff;
  background: #3a3423;

  box-shadow:
    0 10px 0 #2b261a,
    0 14px 25px rgba(0, 0, 0, 0.35);
}

@media (max-width: 400px) {
  .main-page {
    padding: 16px;
  }
}
</style>