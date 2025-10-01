<template>
  <div class="app">
    <!-- Bruker overgang med mode out-in (fjerne gammel view før ny vises) -->
    <transition name="fade-slide" mode="out-in">
      <div :key="view" class="view-wrapper">
        <!-- START VIEW -->
        <section v-if="view === 'start'" class="start-screen">
          <button class="start-btn" @click="startTest">Start testen</button>
          <p class="muted">Trykk for å begynne. Du kan avbryte underveis og starte på nytt senere.</p>
        </section>

        <!-- TEST VIEW -->
        <section v-if="view === 'test'" class="container test-screen">
          <h1>Enkel Belbin‑test</h1>
          <p class="lead">Velg ett svar per spørsmål.</p>

          <div v-for="question in questions" :key="question.id" class="question-block">
            <Question :question="question" v-model="answers[question.id]" />
          </div>

          <div class="buttons">
            <button class="primary" @click="calculate" :disabled="!allAnswered">Fullfør testen</button>
            <button class="secondary" @click="goToStart">Avbryt og gå tilbake til start</button>
          </div>
        </section>

        <!-- RESULT VIEW -->
        <section v-if="view === 'result'" class="container result-screen">
          <Result
            :scores="scores"
            :preferences="preferences"
            :totalQuestions="questions.length"
            :scoringPositive="scoringPositive"
            @back-to-start="goToStart"
          />
          <div class="result-actions">
            <button class="secondary" @click="retakeTest">Ta testen på nytt</button>
            <button class="tertiary" @click="goToStart">Tilbake til startskjermen</button>
          </div>
        </section>
      </div>
    </transition>
  </div>
</template>

<script setup>
import { ref, reactive, computed } from 'vue'
import questionsData from './data/questions.json'
import Question from './components/Question.vue'
import Result from './components/Result.vue'

const questions = questionsData.questions
const preferences = questionsData.preferences

// view: 'start' | 'test' | 'result'
const view = ref('start')

// svar
const answers = reactive({})

// poengsummering
const scores = reactive({ red: 0, blue: 0, green: 0 })

const allAnswered = computed(() => questions.every(q => answers[q.id]))

function startTest() {
  clearAnswers()
  clearScores()
  view.value = 'test'
}

function calculate() {
  clearScores()
  for (const q of questions) {
    const selLabel = answers[q.id]
    if (!selLabel) continue
    const opt = q.options.find(o => o.label === selLabel)
    if (!opt) continue
    for (const k in opt.points) {
      scores[k] += Number(opt.points[k])
    }
  }
  view.value = 'result'
}

function goToStart() {
  clearAnswers()
  clearScores()
  view.value = 'start'
}

function retakeTest() {
  clearAnswers()
  clearScores()
  view.value = 'test'
}

function clearAnswers() {
  for (const q of questions) delete answers[q.id]
}

function clearScores() {
  scores.red = 0
  scores.blue = 0
  scores.green = 0
}
</script>

<style>
/* Generelt */
.app { min-height: 100vh; font-family: Inter, Roboto, Arial, sans-serif; background: #fbfbfd; color: #222; }
.container { max-width: 840px; margin: 2rem auto; padding: 0 1rem; }

/* Startskjerm */
.start-screen { min-height: 70vh; display:flex; flex-direction:column; align-items:center; justify-content:center; gap: 1rem; text-align:center; }
.start-btn {
  padding: 1rem 2rem;
  font-size: 1.1rem;
  border-radius: 10px;
  background: linear-gradient(180deg,#4f46e5,#4338ca);
  color: white; border: none; cursor:pointer;
  box-shadow: 0 8px 20px rgba(67,56,202,0.18);
}
.muted { color: #666; font-size: 0.95rem; }

/* Test skjerm */
.question-block { margin-bottom: 1.2rem; }

/* Buttons */
.buttons { margin-top: 1.2rem; display:flex; gap:0.75rem; }
button.primary { background:#0b74ff; color:#fff; border:none; padding:0.6rem 1rem; border-radius:8px; cursor:pointer; }
button.primary:disabled { opacity:0.5; cursor:not-allowed; }
button.secondary { background:#f3f4f6; color:#111827; border:1px solid #e5e7eb; padding:0.55rem 0.85rem; border-radius:8px; cursor:pointer; }
button.tertiary { background:transparent; color:#374151; border:1px dashed #d1d5db; padding:0.45rem 0.75rem; border-radius:8px; cursor:pointer; }

/* Result actions */
.result-actions { margin-top: 1rem; display:flex; gap:0.6rem; }

/* OVERGANG: fade + litt slide */
.fade-slide-enter-active, .fade-slide-leave-active {
  transition: all 320ms cubic-bezier(.2,.9,.2,1);
}
.fade-slide-enter-from  { opacity: 0; transform: translateY(8px) scale(0.995); }
.fade-slide-enter-to    { opacity: 1; transform: translateY(0) scale(1); }
.fade-slide-leave-from  { opacity: 1; transform: translateY(0) scale(1); }
.fade-slide-leave-to    { opacity: 0; transform: translateY(-8px) scale(0.995); }

/* Små forbedringer for mobil */
@media (max-width:600px) {
  .start-btn { width: 90%; }
  .container { padding: 0 0.8rem; }
}
</style>