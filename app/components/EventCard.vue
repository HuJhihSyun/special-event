<script setup lang="ts">
  interface EventCardProps {
    title: string
    date: string
    description: string
    imageUrl: string
  }

  withDefaults(defineProps<EventCardProps>(), {
    title: '活動標題',
    date: '2024-01-01',
    description: '活動描述',
    imageUrl: 'https://special-event-tau.vercel.app/images/cover.jpg'
  })
</script>

<template>
  <div class="bg-white rounded-lg overflow-hidden shadow-md flex justify-center items-center">
    <img :src="imageUrl" :alt="title" class="w-1/3 h-full object-cover" />
    <article class="p-4 flex flex-col gap-2">
      <h3 class="text-base md:text-lg text-slate-600 font-semibold">{{ title }}</h3>
      <h6 class="text-xs text-gray-500">{{ date }}</h6>
      <p class="text-gray-500 tracking-wide text-xs md:text-sm line-clamp-3">{{ description }}</p>
    </article>
  </div>
</template>

<style scoped></style>
