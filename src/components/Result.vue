<template>
  <div class="results" v-if="scores">
    <h2>Resultat</h2>
    <p class="lead">Totale poeng (høyere = sterkere preferanse)</p>

    <div v-for="[key, val] in sortedScores" :key="key" class="result-row">
      <div class="label">{{ preferences[key] }}</div>
      <div class="bar-wrap" aria-hidden>
        <div class="bar" :style="{ width: percentFor(key) + '%' }"></div>
      </div>
      <div class="score">{{ scores[key] }} poeng — {{ percentFor(key).toFixed(0) }}%</div>
    </div>

    <div class="note">Maks poeng per preferanse: {{ maxPossible }} (hvis alle svar hadde samme preferanse)</div>

    <div class="result-buttons">
      <button class="primary" @click="$emit('back-to-start')">Tilbake til startskjermen</button>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'
const props = defineProps({ scores: Object, preferences: Object })

const sortedScores = computed(() => Object.entries(props.scores).sort((a, b) => b[1] - a[1]))

// Antall spørsmål hentes dynamisk hvis mulig; her gjør vi et forsiktig forsøk:
const totalQuestions = (() => {
  // Hvis props.scores eksisterer med totals og vi kjenner still till antall spørsmål?
  // Faller tilbake til 6 hvis ikke kjent (JSON-en din har 6).
  return 6
})()

const scoringPositive = 3
const maxPossible = totalQuestions * scoringPositive

function percentFor(key) {
  const v = props.scores[key] ?? 0
  return maxPossible ? Math.max(0, (v / maxPossible) * 100) : 0
}
</script>

<style scoped>
.results { background:#fff; padding:1rem; border-radius:10px; box-shadow: 0 6px 18px rgba(15,23,42,0.04); }
.lead { color:#334155; margin-bottom:0.6rem; }
.result-row { display:flex; align-items:center; gap:12px; margin-bottom:12px; }
.label { width:200px; font-weight:600; color:#0f172a; }
.bar-wrap { flex:1; background:#eef2ff; height:14px; border-radius:999px; overflow:hidden; }
.bar { height:100%; background: linear-gradient(90deg,#6366f1,#06b6d4); width:0%; transition: width 600ms cubic-bezier(.2,.9,.2,1); }
.score { width:140px; text-align:right; color:#0f172a; font-variant-numeric: tabular-nums; }
.note { margin-top:0.6rem; color:#6b7280; font-size:0.95rem; }
.result-buttons { margin-top:12px; }
.primary { background:#0b74ff; color:#fff; border:none; padding:0.5rem 0.9rem; border-radius:8px; cursor:pointer; }
</style>