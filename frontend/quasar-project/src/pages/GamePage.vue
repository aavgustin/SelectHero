<template>
  <q-page class="main-page">

    <div class="game-wrapper" :class="{ rotated: forceLandscape }">
      <!-- dio gdje so odbrojava-->
      <div v-if="phase === 'memorize'" class="phase phase-fixed">

        <div class="sucelje">
          <div class="title">
            ZAPAMTI
          </div>
          <!--if će ukolniti odbrojavanje ak je došlo do nula-->
          <div class="timer-klasa" v-if="vrijeme > 0">
            {{ vrijeme }}
          </div>
        </div>

        <div class="board board-fixed">
          <!-- for petlja koja gleda koliko likova ce biti u slotovima-->
          <div
            v-for="slot in slots"
            :key="slot.id"
            class="slot slot-oblik"
            :style="{ backgroundColor: slot.color }"
          >
          <!--v-if ce pokazati likove samo dok je određena faza, kada prođe showchracters postaje netočan-->
            <img
              v-if="showCharacters"
              :src="slot.character"
              class="character character-big"
            />
          </div>
        </div>

      </div>

      <!-- dio gdje igrac unosi likove u slotove -->
      <div v-else-if="phase === 'play'" class="phase phase-fixed">

        <div class="sucelje">
          <div class="title">
            POSTAVI LIKOVE
          </div>
        </div>
        <!-- funkcija onslotclick za postavljanje odabranog lika u taj slot-->
        <div class="board board-fixed">
          <div
            v-for="slot in slots"
            :key="slot.id"
            class="slot slot-oblik"
            :style="{ backgroundColor: slot.color }"
            @click="onSlotClick(slot)"
          >
          <!--if je tu da se slika pokaze samo ako je nes u slotu, a onplacedclick ga makne iz slota-->
            <img
              v-if="slot.placed"
              :src="slot.placed"
              class="character character-big placed"
              @click.stop="onPlacedClick(slot)"
            />
          </div>
        </div>

      </div>

      <!-- izbornik likova koji se mogu kliknuti  -->
       <!--vidljiv samo u play fazi igre, vshow je da se sakrije ako je vec iskorišten-->
      <div v-if="phase === 'play'" class="bank-dock">

        <div
          v-for="item in bank"
          :key="item.id"
          class="bank-card"
          v-show="!item.used"
          @click="selectBankItem(item)"
          :class="{ selected: selectedItem && selectedItem.id === item.id }"
        >
          <img :src="item.img" />
        </div>

      </div>

      <!-- rezultati faza -->
      <div v-else-if="phase === 'reveal'" class="phase phase-fixed">

        <div class="sucelje">
          <div class="title">REZULTAT</div>

          <!-- broj točnih i ukupnih -->
          <div class="score-pill">
            {{ score }} / {{ totalSlots }}
          </div>
        </div>
        <!--ozanke bojom koji su slotovi točni a koji ne kada su zadovoljeni uvjeti da je faza gotova-->
        <div class="board board-fixed">
          <div
            v-for="slot in slots"
            :key="slot.id"
            class="slot slot-oblik"
            :class="{
              correct: slot.placed === slot.character,
              wrong: slot.placed && slot.placed !== slot.character
            }"
            :style="{ backgroundColor: slot.color }"
          >
            <img
              v-if="slot.placed"
              :src="slot.placed"
              class="character character-big"
            />
          </div>
        </div>

      </div>

      <!-- igraj ponovno meni -->
      <div v-else-if="phase === 'result'" class="result">

        <div class="title">
          KRAJ IGRE
        </div>

        <div class="result-buttons">
          <q-btn
            label="IGRAJ PONOVO"
            class="menu-btn"
            unelevated
            no-caps
            @click="restart"
          />

          <q-btn
            label="GLAVNI IZBORNIK"
            class="menu-btn"
            unelevated
            no-caps
            @click="goHome"
          />
        </div>

      </div>

    </div>

  </q-page>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'
import { useRoute, useRouter } from 'vue-router'

import lion from 'src/slike/lion.png'
import hippo from 'src/slike/hippo.png'
import bird from 'src/slike/bird.png'
import zebra from 'src/slike/zebra.png'
import dog from 'src/slike/dog.png'

import musicFile from 'src/zvuk/music.mp3'
import clickFile from 'src/zvuk/click1.mp3'

const route = useRoute()
const router = useRouter()

const mode = route.query.mode

const phase = ref('memorize')
const vrijeme = ref(mode === 'easy' ? 10 : 8)
const showCharacters = ref(true)

const slots = ref([])
const bank = ref([])
const score = ref(0)
const totalSlots = ref(0)

const selectedItem = ref(null)
const showResult = ref(false)

const isMobile = ref(false)
const forceLandscape = ref(false)

const music = new Audio(musicFile)
const clickSound = new Audio(clickFile)

function checkDevice () {
  const w = window.innerWidth
  const h = window.innerHeight

  isMobile.value = w < 1024
  forceLandscape.value = isMobile.value && h > w
}

const colors = ['#ff6b6b', '#4dabf7', '#ffd43b', '#69db7c', '#b197fc']

const characters = [
  lion,
  hippo,
  bird,
  zebra,
  dog
]

//mathrandom kako bi kloirana lista bio zapravo random, a kopija je da se prava lista ne izmjeni
function shuffle (array) {
  return [...array].sort(() => Math.random() - 0.5)
}

function initGame () {
  const count = mode === 'easy' ? 3 : 5
  totalSlots.value = count

//nasumični izbor životinja i boja iz njihovih varijabli
  const selectedCharacters = shuffle(characters).slice(0, count)
  const selectedColors = shuffle(colors).slice(0, count)

//stvaranje objekta od "i" životinje i boje
  const assigned = selectedCharacters.map((char, i) => ({
    id: i,
    color: selectedColors[i],
    character: char,
    placed: null
  }))

  slots.value = shuffle(assigned)

// izbor životinja u banci mora odgovarati onome koji su prikazani
  bank.value = shuffle(
    selectedCharacters.map((img, i) => ({
      id: i,
      img,
      used: false
    }))
  )
}

//funkcija koja mijenja fazu kada je timer nula, i koja se pokreće na play again
function startTimer () {
  const interval = setInterval(() => {
    vrijeme.value--

    if (vrijeme.value <= 0) {
      clearInterval(interval)
      phase.value = 'play'
      showCharacters.value = false
    }
  }, 1000)
}

//pohrana odabrane životinje iz banke u varijablu
function selectBankItem (item) {
  clickSound.currentTime = 0
  clickSound.play()

  selectedItem.value = item
}

//postavljanje odabrane životinje u neki slot
function onSlotClick (slot) {
  if (!selectedItem.value) return

  //zamjena životinje u slotu ako vec postoji
  if (slot.placed) {
    const old = bank.value.find(b => b.img === slot.placed)
    if (old) old.used = false
  }

  slot.placed = selectedItem.value.img
  selectedItem.value.used = true
  selectedItem.value = null

  checkIfFinished()
}

//vracanje zivotinje iz slota u banku
function onPlacedClick (slot) {
  const item = bank.value.find(b => b.img === slot.placed)
  if (item) item.used = false

  slot.placed = null
}

function checkIfFinished () {
  const allFilled = slots.value.every(s => s.placed !== null)

  if (allFilled) {
    startRevealPhase()
  }
}

function calculateScore () {
  score.value = slots.value.filter(s =>
    s.placed === s.character
  ).length
}

//prikaz rezultata kada je gotovo
function startRevealPhase () {
  calculateScore()
  showResult.value = true
  phase.value = 'reveal'

  setTimeout(() => {
    phase.value = 'result'
  }, 3000)
}

function restart () {
  music.pause()
  music.currentTime = 0
  vrijeme.value = mode === 'easy' ? 10 : 8
  music.play()

  initGame()
  startTimer()
  showCharacters.value = true
  phase.value = 'memorize'
}

function goHome () {
  music.pause()
  music.currentTime = 0

  router.push('/')
}

onMounted(() => {
  initGame()
  startTimer()
  checkDevice()

  music.loop = true
  music.volume = 0.2
  music.play()

  window.addEventListener('resize', checkDevice)
  window.addEventListener('orientationchange', checkDevice)
})

onBeforeUnmount(() => {
  music.pause()

  window.removeEventListener('resize', checkDevice)
  window.removeEventListener('orientationchange', checkDevice)
})
</script>

<style scoped>
.main-page {
  background: linear-gradient(#e9d6cb, #e8c8b0);
  padding: 16px;
}

.game-wrapper {
  width: 100%;
  height: 100%;
  display: flex;
  justify-content: center;
}

.game-wrapper.rotated {
  position: fixed;
  top: 50%;
  left: 50%;
  width: 100vh;
  height: 100vw;
  transform: translate(-50%, -50%) rotate(90deg);
  transform-origin: center;
}

.phase-fixed {
  width: 100%;
  max-width: 1100px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 18px;
}

.sucelje {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
}

.title {
  font-family: system-ui, sans-serif;
  font-weight: 900;
  color: #2d3a4b;
  text-align: center;
  font-size: clamp(22px, 4vw, 48px);
}

.timer-klasa {
  padding: 10px 26px;
  border-radius: 999px;
  font-size: clamp(18px, 3.5vw, 28px);
  font-weight: 900;
  color: #fff;
  background: linear-gradient(145deg, #3a3423, #1f1b12);
}

.score-pill {
  font-size: clamp(18px, 3.5vw, 28px);
  font-weight: 900;
  color: #2d3a4b;
}

.board-fixed {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: clamp(8px, 1.5vw, 16px);
}

.slot {
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 14px;
  position: relative;
  overflow: hidden;
}

.slot-oblik {
  height: clamp(200px, 20vh, 260px);
  aspect-ratio: 3 / 4;
}

.character-big {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%) scale(1.6);
  max-width: 85%;
  max-height: 85%;
  object-fit: contain;
}

.correct {
  outline: 4px solid #2ecc71;
}

.wrong {
  outline: 4px solid #e74c3c;
}

.bank-dock {
  position: fixed;
  bottom: 0;
  left: 0;
  width: 100%;
  display: flex;
  justify-content: center;
  gap: 18px;
  padding: 14px;
  background: rgba(20, 20, 20, 0.35);
  backdrop-filter: blur(14px);
}

.bank-card {
  width: clamp(70px, 10vw, 120px);
  height: clamp(70px, 10vw, 120px);
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 16px;
  background: rgba(255, 255, 255, 0.08);
  cursor: pointer;
}

.bank-card.selected {
  outline: 3px solid #ffd43b;
}

.bank-card img {
  width: 80%;
  height: 80%;
  object-fit: contain;
}

.result {
  text-align: center;
  width: 100%;
}

.result-buttons {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 14px;
  margin-top: 20px;
}

.menu-btn {
  width: min(500px, 90vw);
  height: clamp(60px, 10vw, 90px);
  font-family: system-ui, sans-serif;
  font-size: clamp(18px, 4.5vw, 32px);
  font-weight: 800;
  border-radius: 10px;
  color: #ffffff;
  background: #3a3423;
  box-shadow: 0 10px 0 #2b261a, 0 14px 25px rgba(0, 0, 0, 0.35);
}
</style>