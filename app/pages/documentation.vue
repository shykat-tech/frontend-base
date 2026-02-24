<script setup lang="ts">
import { marked } from "marked";

// Array of markdown file paths (from /public)
const markdownFiles = ["/content/flow.md", "/content/files.md"];

// Store parsed HTML for each file
const htmlContents = ref<string[]>([]);

onMounted(async () => {
  const results = await Promise.all(
    markdownFiles.map(async (path) => {
      const response = await fetch(path);
      const markdownText = await response.text();
      return marked.parse(markdownText);
    }),
  );

  htmlContents.value = results;
});
</script>

<template>
  <div class="documentation">
    <h1>Documentation</h1>
    <p>This is the documentation page.</p>

    <div class="docs">
      <div
        v-for="(content, index) in htmlContents"
        :key="index"
        class="markdown-container"
        v-html="content"
      ></div>
    </div>
  </div>
</template>

<style scoped lang="scss">
.documentation {
  width: 40%;
  margin: 0 auto;
}
.docs {
  margin-top: 20px;
}
</style>
