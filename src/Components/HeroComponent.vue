<script lang="ts" setup>
import LoadingDots from '@/Components/UI/LoadingDots.vue'
import { useMediaQuery } from '@vueuse/core'
import { ref, watch } from 'vue'
import mobileBackground from '@/images/bg-today-small.svg'
import desktopBackground from '@/images/bg-today-large.svg'

interface Props {
  iconUrl: string
  loading: boolean
}
defineProps<Props>()
const isMobile = useMediaQuery('(max-width: 767px)')
const headerBackground = ref(desktopBackground)

watch(isMobile, (mobile) => {
  mobile
    ? (headerBackground.value = mobileBackground)
    : (headerBackground.value = desktopBackground)
})
</script>

<template>
  <div
    :class="loading ? 'bg-neutral-800' : ''"
    :style="{ backgroundImage: `url(${headerBackground})` }"
    class="py-10 md:py-20 px-6 mb-8 lg:mb-0 w-full bg-cover bg-center p-4 rounded-20"
  >
    <div v-if="loading" class="flex flex-col justify-between items-center h-full">
      <LoadingDots />
      <p>Loading...</p>
    </div>

    <div
      class="flex flex-row justify-center sm:justify-between items-center gap-8 flex-wrap md:flex-nowrap"
    >
      <div v-if="!loading" class="flex flex-col gap-3 items-center sm:items-start">
        <div class="text-preset-4">
          <slot name="location" />
        </div>
        <div class="text-preset-6">
          <slot name="date" />
        </div>
      </div>
      <div
        v-if="!loading"
        class="flex flex-row justify-center sm:justify-end grow items-center gap-8"
      >
        <img :src="iconUrl" alt="conditions" class="max-h-13 md:max-h-30 max-w-30 shrink" />
        <div class="text-preset-1 font-italic!">
          <slot name="temperature" />
        </div>
      </div>
    </div>
  </div>
</template>
