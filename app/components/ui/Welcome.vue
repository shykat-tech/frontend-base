<script setup lang="ts">
import { ArrowUpRight01Icon } from "@hugeicons/core-free-icons";
import { HugeiconsIcon } from "@hugeicons/vue";

const installedModules = [
  { name: "GSAP", img: "gsap.png" },
  { name: "Locomotive", img: "locomotive.jpg" },
  { name: "SASS", img: "sass.png" },
  { name: "Hugeicon", img: "hugeicon.png" },
  { name: "Typescript", img: "typescript.png" },
  { name: "NuxtImage", img: "nuxt.png" },
];
</script>

<template>
  <div class="welcome">
    <div class="gradient" />

    <div class="content">
      <h1>Welcome</h1>
      <p>This is our base project structure. Feel free to customize it!</p>

      <div class="installed-modules">
        <span class="top-span">Installed Modules</span>

        <div class="modules-grid">
          <div
            class="module"
            v-for="module in installedModules"
            :key="module.name"
          >
            <NuxtImg
              :src="module.img"
              :alt="module.name"
              width="56"
              height="56"
            />
            <span>{{ module.name }}</span>
          </div>
        </div>
      </div>
      <button>
        <NuxtLink to="/documentation" class="explore-btn">
          Explore Documentation

          <HugeiconsIcon :icon="ArrowUpRight01Icon" />
        </NuxtLink>
      </button>
    </div>
  </div>
</template>

<style scoped lang="scss">
.welcome {
  width: 100%;
  height: 100vh;
  background-color: #101010;
  position: relative;
  @include flex(center, center, column);

  .gradient {
    position: absolute;
    top: 0;
    left: 40%;
    width: 20%;
    height: 200%;
    transform: skewX(-30deg);
    background: #ffdaba;
    pointer-events: none;
    z-index: 0;
    opacity: 0.3;
    filter: blur(150px);
  }

  .content {
    position: relative;
    z-index: 1;
    text-align: center;
  }

  h1 {
    font-size: 64px;
    color: #ffdaba;
  }

  p {
    font-size: 18px;
    margin-top: 0.5rem;
    margin-bottom: 2rem;
    color: rgba(255, 255, 255, 0.6);
  }

  .installed-modules {
    .top-span {
      font-size: 18px;
      font-weight: 400;
      color: rgba(255, 218, 186, 0.6);
      margin-bottom: 0.75rem;

      display: block;
      text-align: center;
    }
    .modules-grid {
      display: grid;
      grid-template-columns: repeat(6, 1fr);
      gap: 0.75rem;

      &:hover .module {
        opacity: 0.5;
      }

      .module {
        @include flex(center, center, column, wrap, 0.5rem);
        padding: 0.75rem 0.5rem;
        border: 1px solid rgba(255, 218, 186, 0.1);
        background: rgba(255, 218, 186, 0.1);
        border-radius: 8px;
        transition: all 0.3s ease;

        img {
          border-radius: 8px;
          object-fit: cover;
        }

        span {
          font-size: 14px;
          font-weight: 500;
          color: #ffdaba;
        }

        &:hover {
          background-color: rgba(0, 0, 0, 0.5);
          opacity: 1;
        }
      }
    }
  }

  button {
    margin-top: 2.5rem;
    padding: 0.75rem 1.5rem;
    font-size: 16px;
    background-color: rgba(255, 218, 186, 0.8);
    border: none;
    border-radius: 4px;
    cursor: pointer;
    border: 1px solid rgba(255, 218, 186, 1);
    transition: all 0.3s ease;

    a {
      color: #101010;
      text-decoration: none;
      @include flex(center, center, row, nowrap, 0.5rem);
    }

    &:hover {
      background-color: rgba(255, 218, 186, 0.6);
    }
  }
}
</style>
