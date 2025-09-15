<script setup lang="ts">
  const events = [
    {
      id: 1,
      title: '甜蜜出走日：愛語十三期家庭局一日小旅行',
      date: '2025-09-13',
      description:
        '親愛的十三期家庭局，在日常的忙碌與服事中，是時候牽起彼此的手，來一場輕鬆又充電的小旅行啦～一起拍照、放鬆、留下屬於你們的甜蜜盛夏回憶！',
      imageUrl: 'https://special-event-tau.vercel.app/images/cover.jpg'
    }
  ]
</script>

<template>
  <div>
    <section class="pt-5 w-11/12 sm:w-5/6 md:w-4/5 mx-auto">
      <h2 class="text-slate-500 text-xl font-bold mb-4 pb-2 border-b border-b-slate-300">歷史活動紀錄</h2>
      <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
        <EventCard
          v-for="event in events"
          :key="event.id"
          :title="event.title"
          :date="event.date"
          :description="event.description"
          :imageUrl="event.imageUrl"
        />
      </div>
    </section>
  </div>
</template>
