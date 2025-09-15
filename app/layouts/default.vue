<script setup lang="ts">
  const config = useRuntimeConfig()
  useSeoMeta({
    title: config.public.title,
    description: config.public.description,
    ogTitle: config.public.title,
    ogDescription: config.public.description,
    ogImage: 'https://special-event-tau.vercel.app/images/cover.jpg'
  })
</script>

<template>
  <div class="bg-slate-200 w-full min-h-screen">
    <slot />
  </div>
</template>
