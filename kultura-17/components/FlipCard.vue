<script setup lang="ts">
import { computed, ref } from 'vue'

const props = defineProps<{ name: string, title: string, date: string, where?: string }>()
const all = import.meta.glob('../images/*.jpg', { eager: true, import: 'default' }) as Record<string, string>
const src = computed(() => all[`../images/${props.name}.jpg`])
const flipped = ref(false)
</script>

<template>
  <div class="flip" :class="{ flipped }" @click="flipped = !flipped">
    <div class="inner">
      <div class="face front">
        <img :src="src" alt="">
        <span class="q">❓ Що це?</span>
      </div>
      <div class="face back">
        <div class="t">{{ title }}</div>
        <div class="d">{{ date }}</div>
        <div v-if="where" class="w">{{ where }}</div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.flip { perspective: 900px; cursor: pointer; height: 170px; }
.inner { position: relative; width: 100%; height: 100%; transition: transform .7s cubic-bezier(.3, 1.4, .5, 1); transform-style: preserve-3d; }
.flipped .inner { transform: rotateY(180deg); }
.face { position: absolute; inset: 0; border-radius: 14px; overflow: hidden; backface-visibility: hidden; border: 2px solid rgba(232, 185, 79, .7); box-shadow: 0 8px 22px rgba(0, 0, 0, .45); }
.front img { width: 100%; height: 100%; object-fit: cover; transition: transform .4s; }
.flip:hover .front img { transform: scale(1.08); }
.q { position: absolute; left: 8px; bottom: 8px; padding: 2px 10px; border-radius: 999px; background: rgba(20, 10, 8, .75); color: #f6d98b; font-size: .75rem; font-weight: 700; }
.back { transform: rotateY(180deg); display: flex; flex-direction: column; justify-content: center; align-items: center; text-align: center; padding: 10px; background: linear-gradient(160deg, #7a1e1e, #3b0d0d); }
.t { font-weight: 800; font-size: .92rem; color: #fff3c4; line-height: 1.2; }
.d { margin-top: 6px; font-size: 1.05rem; font-weight: 900; color: #e8b94f; }
.w { margin-top: 4px; font-size: .7rem; opacity: .8; color: #f3e3c3; }
</style>
