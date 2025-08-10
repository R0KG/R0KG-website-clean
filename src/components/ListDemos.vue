<script setup lang="ts">
const demos = [
  { name: 'CSV Wrangler', path: '/demo/CSV-Wrangler/index.html', desc: 'Filter/select/export CSVs in-browser' },
  { name: 'Log Slicer', path: '/demo/Log-Slicer/index.html', desc: 'Query local log files client-side' },
  { name: 'Markdown Kanban', path: '/demo/Markdown-Kanban/index.html', desc: 'Simple kanban backed by Markdown' },
  { name: 'LLM Attention Explorer', path: '/demo/LLM-Attention/index.html', desc: 'Explore attention across layers and heads' },
  { name: 'LLM Embedding Projector', path: '/demo/LLM-Embedding-Projector/index.html', desc: 'PCA/t‑SNE of embeddings with CSV/JSON upload' },
  { name: 'Excalidraw', path: 'https://excalidraw.com', desc: 'Online whiteboard for hand‑drawn diagrams' },
]
</script>

<template>
  <div class="max-w-300 mx-auto">
    <div class="prose pb5 mx-auto mt10 text-center">
      <div class="project-grid py-2 max-w-500 w-max mx-auto" grid="~ cols-1 md:cols-2 gap-4 lg:cols-3">
        <a v-for="d in demos" :key="d.name" class="item relative flex items-center" :href="d.path" target="_blank" :title="d.name">
          <div class="flex-auto">
            <div class="text-normal">{{ d.name }}</div>
            <div class="desc text-sm opacity-50 font-normal">{{ d.desc }}</div>
          </div>
        </a>
      </div>
    </div>
  </div>
</template>

<style scoped>
.project-grid a.item {
  background: transparent;
  font-size: 1.1rem;
  width: 350px;
  max-width: 100%;
  padding: 0.5rem 0.875rem 0.875rem;
  border-radius: 6px;
}
.project-grid a.item:hover {
  background: #88888811;
}
</style>
