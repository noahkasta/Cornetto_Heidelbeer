<template>
  <main id="main-content" class="page-container" tabindex="-1">
    <slot />
  </main>
</template>

<style scoped>
.page-container {
  max-width: 64rem;
  margin: 0 auto;
  padding: var(--spacing-section) var(--space-5);
}

.page-container:focus-visible {
  outline: 5px solid var(--color-focus-ring);
  outline-offset: -5px;
}
</style>