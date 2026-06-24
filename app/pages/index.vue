<template>
  <section class="hero">
    <div class="hero-inner">
      <span class="hero-eyebrow">Designer & Developer</span>
      <h1 class="hero-headline">
        I craft things<br />
        for the <em>web</em>.
      </h1>
      <p class="hero-sub">
        I'm a full-stack developer based in Eldoret, Kenya. I build fast, accessible,
        and thoughtful digital experiences — from solo projects to team
        collaborations.
      </p>
      <div class="hero-cta">
        <NuxtLink to="/about" class="btn btn-primary">About me</NuxtLink>
        
      </div>
    </div>

    <div class="hero-work">
      <p class="work-label">Selected work</p>
      <ul class="work-list">
        <li v-for="project in projects" :key="project.title" class="work-item">
          <a :href="project.url" target="_blank" rel="noopener" class="work-link">
            <span class="work-title">{{ project.title }}</span>
            <span class="work-tech">{{ project.tech }}</span>
          </a>
        </li>
      </ul>
    </div>
  </section>
</template>

<script setup lang="ts">
useHead({
  title: 'Kibet Victor — Designer & Developer',
  meta: [
    {
      name: 'description',
      content:
        'Personal portfolio and blog of Kibet Victor, a full-stack developer specialising in Vue, Nuxt, and modern web tooling.',
    },
  ],
})

const projects = [
  { title: 'Project Alpha', tech: 'Nuxt · TypeScript · Tailwind', url: '#' },
  { title: 'Project Beta', tech: 'Vue · Node · PostgreSQL', url: '#' },
  { title: 'Project Gamma', tech: 'SvelteKit · Cloudflare Workers', url: '#' },
]
</script>
