<template>
  <q-page class="main-page flex flex-center column">

    <q-btn
      round
      icon="help"
      class="help-btn"
      unelevated
      @click="showInstructions = true"
    />

    <img
      :src="bgArt"
      class="baner"
      alt="baner igre"
    />

    <div class="title">
      ŽIVOTINJSKI MEMORY
    </div>

    <q-btn
      label="IGRAJ"
      class="menu-btn q-mb-lg"
      unelevated
      no-caps
      @click="goToChoose"
    />

    <q-btn
      label="IZAĐI"
      class="menu-btn"
      unelevated
      no-caps
      @click="exitApp"
    />

    <q-dialog v-model="showInstructions">
      <q-card class="instructions-card">

        <q-card-section>
          <div class="instructions-title">
            KAKO IGRATI?
          </div>
        </q-card-section>

        <q-card-section class="instructions-text">
          1. Klikni gumb <b>IGRAJ</b>.<br><br>

          2. Odaberi laganu ili tešku razinu.<br><br>

          3. Zapamti redoslijed životinja prije nego vrijeme istekne.<br><br>

          4. Kada slike nestanu, klikni životinje na dnu ekrana.<br><br>

          5. Postavi ih na mjesta gdje su bile prije.
        </q-card-section>

        <q-card-actions align="center">
          <q-btn
            label="ZATVORI"
            class="close-btn"
            unelevated
            no-caps
            v-close-popup
          />
        </q-card-actions>

      </q-card>
    </q-dialog>

  </q-page>
</template>

<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import bgArt from 'src/slike/bgart2.png'

const router = useRouter()

const showInstructions = ref(false)

function goToChoose () {
  router.push('/choose')
}

function exitApp () {
  if (window?.electronAPI?.closeApp) {
    window.electronAPI.closeApp()
  } else {
    window.close()
  }
}
</script>

<style scoped>
.main-page {
  background: linear-gradient(#e8e9cb, #e6e8b0);
  padding: 24px;
  position: relative;
}

.help-btn {
  position: absolute;
  top: 20px;
  right: 20px;
  background: #3a3423;
  color: white;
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
  padding-bottom: 75px;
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

.instructions-card {
  width: min(500px, 90vw);
  border-radius: 20px;
  padding: 10px;
}

.instructions-title {
  text-align: center;
  font-size: 28px;
  font-weight: 900;
  color: #2d3a4b;
}

.instructions-text {
  font-size: 20px;
  line-height: 1.7;
  color: #2d3a4b;
}

.close-btn {
  width: 100%;
  height: 55px;

  font-size: 20px;
  font-weight: 800;

  border-radius: 12px;

  color: white;
  background: #3a3423;
}

@media (max-width: 400px) {
  .main-page {
    padding: 16px;
  }
}
</style>