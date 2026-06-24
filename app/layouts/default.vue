<template>
  <div class="site-wrapper">
    <header class="site-header">
      <nav class="nav">
        <NuxtLink to="/" class="nav-logo">Kibet Victor</NuxtLink>
        <ul class="nav-links">
          <li><NuxtLink to="/" class="nav-link">Home</NuxtLink></li>
          <li><NuxtLink to="/about" class="nav-link">About</NuxtLink></li>
          
        </ul>
      </nav>
    </header>

    <main class="site-main">
      <slot />
    </main>

    <footer class="site-footer">
      <p>© {{ new Date().getFullYear() }} Kibet Victor. Built with Nuxt 3.</p>
    </footer>
  </div>
</template>

<script setup lang="ts">
// No additional setup needed — layout is purely structural
</script>
