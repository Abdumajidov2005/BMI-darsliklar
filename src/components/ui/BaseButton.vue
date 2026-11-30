<script setup></script>

<template>
  <component
    :is="tag"
    :to="to"
    :class="classes"
    :disabled="disabled || loading"
  >
    <slot />
  </component>
</template>
