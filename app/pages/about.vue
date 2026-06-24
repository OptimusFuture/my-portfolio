<template>
  <article class="about">
    <header class="about-header">
      <h1 class="about-headline">About</h1>
      <p class="about-intro">
        A little about who I am, how I work, and what I'm currently focused on.
      </p>
    </header>

    <div class="about-body">
      <section class="about-section">
        <h2 class="section-title">Background</h2>
        <p>
          I'm Kibet Victor, a developer and designer with 2 years of experience
          building products on the web. I started out in front-end development and
          gradually moved toward full-stack development, driven by a love of
          clean interfaces and reliable systems.
        </p>
        <p>
          I care deeply about performance, accessibility, and the craft of writing
          code that's easy to understand months later. I'm currently available for
          freelance projects and open to full-time roles.
        </p>
      </section>

      <section class="about-section">
        <h2 class="section-title">Currently</h2>
        <ul class="current-list">
          <li v-for="item in current" :key="item">{{ item }}</li>
        </ul>
      </section>

      <section class="about-section">
        <h2 class="section-title">Skills</h2>
        <div class="skills-grid">
          <div v-for="group in skills" :key="group.category" class="skill-group">
            <p class="skill-category">{{ group.category }}</p>
            <p class="skill-items">{{ group.items.join(', ') }}</p>
          </div>
        </div>
      </section>

      <section class="about-section about-contact">
        <h2 class="section-title">Get in touch</h2>
        <p>
          The best way to reach me is via
          <a href="mailto:victor19kibet@gmail.com" class="text-link">email</a>. You can
          also find me on
          <a href="https://github.com/OptimusFuture" target="_blank" rel="noopener" class="text-link">GitHub</a>
          and
          <a href="https://www.linkedin.com/in/victor-komole" target="_blank" rel="noopener" class="text-link">LinkedIn</a>.
        </p>
      </section>
    </div>
  </article>
</template>

<script setup lang="ts">
useHead({
  title: 'About — Kibet Victor',
  meta: [
    {
      name: 'description',
      content: 'Background, skills, and contact info for Kibet Victor.',
    },
  ],
})

const current = [
  'Building a quant backtesting platform',
  'Working on a quant pipeline',
  'Reading: "Clean Code by Robert C. Martin"',
]

const skills = [
  {
    category: 'Frontend',
    items: ['Vue 3', 'Nuxt 3', 'TypeScript', 'CSS / Tailwind'],
  },
  {
    category: 'Backend',
    items: ['Node.js', 'PostgreSQL', 'Prisma', 'REST & GraphQL'],
  },
  {
    category: 'Tooling',
    items: ['Vite', 'Vitest', 'Docker', 'GitHub Actions'],
  },
]
</script>
