<template>
  <div class="question" v-if="question">
    <h3 class="q-title">{{ question.id }}. {{ question.text }}</h3>
    <div class="options">
      <label v-for="opt in question.options" :key="opt.label" class="option">
        <input
          type="radio"
          :name="'q' + question.id"
          :value="opt.label"
          v-model="modelAnswer"
        />
        <span class="opt-label"><strong>{{ opt.label }})</strong></span>
        <span class="opt-text">{{ opt.text }}</span>
      </label>
    </div>
  </div>
</template>

<script setup>
import { defineProps, ref, watch } from 'vue'

const props = defineProps({
  question: Object,
  modelValue: String
})

const emit = defineEmits(['update:modelValue'])

const modelAnswer = ref(props.modelValue ?? '')

watch(modelAnswer, (val) => {
  emit('update:modelValue', val)
})
</script>

<style scoped>
.q-title { margin: 0 0 0.4rem 0; font-size: 1rem; color:#0f172a; }
.options { margin-top: 0.4rem; display:flex; flex-direction:column; gap:0.5rem; }
.option { display:flex; gap:0.6rem; align-items:flex-start; padding:0.4rem; border-radius:8px; cursor:pointer; }
.option input[type="radio"] { margin-top: 3px; }
.option:hover { background: rgba(15,23,42,0.03); }
.opt-label { width: 34px; color:#111827; }
.opt-text { color:#374151; }
</style>