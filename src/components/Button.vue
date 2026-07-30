<script setup></script>

<template>
  <button class="btn">
    <slot />
  </button>
</template>

<style scoped>
.btn {
  border: none;
  border-radius: 100px;
  background: var(--color-btn-blue);
  padding: 16px 10px;
  font-family: var(--font);
  font-size: 24px;
  font-weight: 600;
  color: var(--color-primary);
  cursor: pointer;
  width: 335px;
}
</style>
