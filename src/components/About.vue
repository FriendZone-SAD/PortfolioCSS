<script setup>
const activities = [
  {
    title: 'Web Development Projects',
    desc: 'Created responsive websites and applications using Vue.js, TailwindCSS, and REST APIs.',
    icon: '💻'
  },
  {
    title: 'Hardware & Maker Projects',
    desc: 'Designed and assembled a portable Raspberry Pi gaming console including soldering, switch wiring, and Linux configuration.',
    icon: '🔧'
  },
  {
    title: 'Team Collaboration',
    desc: 'Participated in university group projects involving system design, frontend development, and project presentation.',
    icon: '🤝'
  },
  {
    title: 'Self-Learning',
    desc: 'Actively learning modern web technologies, UI/UX concepts, and backend development through hands-on projects.',
    icon: '📚'
  }
]
</script>

<template>
  <section id="experience" class="mb-32">
    <h2 class="text-3xl font-bold mb-8">Experience & Activities</h2>
    <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
      <div v-for="item in activities" :key="item.title"
        class="p-6 card-bg rounded-xl shadow-sm border border-accent hover:border-accent-hover transition-colors">
        <div class="text-3xl mb-4">{{ item.icon }}</div>
        <h3 class="text-xl font-bold mb-3 text-accent">{{ item.title }}</h3>
        <p class="text-subtle text-sm leading-relaxed">{{ item.desc }}</p>
      </div>
    </div>
  </section>
</template>