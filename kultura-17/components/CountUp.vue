<script setup lang="ts">
import { onMounted, ref } from 'vue'
import { onSlideEnter } from '@slidev/client'

const props = withDefaults(defineProps<{ to: number, ms?: number }>(), { ms: 1600 })
const v = ref(0)
function run() {
  const t0 = performance.now()
  const step = (t: number) => {
    const p = Math.min(1, (t - t0) / props.ms)
    v.value = Math.round(props.to * (1 - (1 - p) ** 3))
    if (p < 1) requestAnimationFrame(step)
  }
  requestAnimationFrame(step)
}
onMounted(run)
onSlideEnter(run)
</script>

<template>
  <span>{{ v.toLocaleString('uk-UA') }}</span>
</template>
