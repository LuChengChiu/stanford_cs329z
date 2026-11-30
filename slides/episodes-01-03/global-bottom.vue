<template>
  <div v-if="$nav.currentPage > 1" class="deck-page-number" aria-label="Slide number">
    {{ $nav.currentPage }}
  </div>
</template>

<style scoped>
.deck-page-number {
  position: fixed;
  right: 66px;
  bottom: 8px;
  color: #ccff5f;
  font: 800 13px/1 'Avenir Next', 'Helvetica Neue', sans-serif;
  letter-spacing: .12em;
  z-index: 50;
}
</style>
