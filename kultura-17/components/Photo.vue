<script setup lang="ts">
import { computed } from 'vue'

const props = withDefaults(defineProps<{
  name: string
  caption?: string
  nmt?: string
  kb?: boolean
  fit?: 'cover' | 'contain'
  h?: string
  remote?: string
}>(), { fit: 'cover', h: '300px', kb: true })

const all = import.meta.glob('../images/*.jpg', { eager: true, import: 'default' }) as Record<string, string>
const src = computed(() => all[`../images/${props.name}.jpg`])

function onRemoteError(e: Event) {
  (e.target as HTMLImageElement).style.display = 'none'
}
</script>

<template>
  <figure class="photo" :style="{ height: h }">
    <div class="frame">
      <img :src="src" :class="{ kb }" :style="{ objectFit: fit }" alt="">
      <img v-if="remote" :src="remote" class="remote" :class="{ kb }" :style="{ objectFit: fit }" referrerpolicy="no-referrer" alt="" @error="onRemoteError">
    </div>
    <div v-if="nmt" class="nmt">НМТ</div>
    <figcaption v-if="caption">{{ caption }}</figcaption>
  </figure>
</template>

<style scoped>
.photo { position: relative; margin: 0; display: flex; flex-direction: column; }
.frame {
  position: relative; flex: 1; min-height: 0; overflow: hidden; border-radius: 14px;
  border: 2px solid rgba(232, 185, 79, .75);
  box-shadow: 0 10px 30px rgba(0, 0, 0, .45), 0 0 0 6px rgba(232, 185, 79, .08);
  background: #1a1210;
}
.frame img { position: absolute; inset: 0; width: 100%; height: 100%; }
.kb { animation: kb 18s ease-in-out infinite alternate; transform-origin: 60% 40%; }
@keyframes kb { from { transform: scale(1); } to { transform: scale(1.12) translate(-1.5%, -1%); } }
figcaption {
  margin-top: 6px; font-size: .72rem; line-height: 1.25; text-align: center; color: #f3e3c3; opacity: .85;
}
.nmt {
  position: absolute; top: -12px; right: -12px; z-index: 3;
  width: 56px; height: 56px; border-radius: 50%;
  display: grid; place-items: center;
  font-weight: 900; font-size: .8rem; letter-spacing: .04em; color: #3b0d0d;
  background: radial-gradient(circle at 35% 30%, #fff3c4, #e8b94f 55%, #b07a1c);
  border: 3px dashed #7a1e1e;
  box-shadow: 0 0 0 3px #e8b94f, 0 6px 18px rgba(0, 0, 0, .5);
  transform: rotate(-12deg);
  animation: stamp .7s cubic-bezier(.2, 1.6, .4, 1) both, pulse 2.4s 1s ease-in-out infinite;
}
@keyframes stamp { from { transform: rotate(-30deg) scale(2.2); opacity: 0; } to { transform: rotate(-12deg) scale(1); opacity: 1; } }
@keyframes pulse { 50% { box-shadow: 0 0 0 3px #e8b94f, 0 0 22px 6px rgba(232, 185, 79, .55); } }
</style>
