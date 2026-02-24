<script setup lang="ts"></script>

<template>
  <div class="text">
    <h1>🎉 Yes!</h1>
    <p>The smooth scrolling is working!</p>
  </div>
</template>

<style scoped lang="scss">
.text {
  width: 100%;
  height: 100vh;

  background-color: #101010;
  @include flex(end, end, column);
  padding: 10rem;

  h1,
  p {
    width: 100%;
    z-index: 1;
    text-wrap: balance;
    font-size: 120px;
    text-align: right;
    font-weight: 600;
    color: #ffdaba;
  }
}
</style>
