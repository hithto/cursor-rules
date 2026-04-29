# Vue 3 + Vite frontend rules

## Core style

- Use Vue 3 Composition API and prefer `<script setup>` for new SFCs.
- Keep one component per `.vue` file.
- Component names use PascalCase.
- Composables use `useXxx` naming.
- Keep API calls out of deeply nested UI code. Use a small API module or composable.
- Prefer `ref` for primitives and `reactive` for cohesive objects like search forms or paging state.
- Avoid excessive `watch`; prefer explicit event handlers for query/search/save flows.

## Vite guidance

- Keep Vite configuration minimal and explicit.
- Do not add new plugins unless the project needs them.
- Keep build output compatible with existing ASP.NET/Razor/static-file deployment.
- Do not change asset paths or base paths without checking production hosting behavior.

## Vue + existing jQuery/Razor coexistence

- Do not rewrite existing jQuery helpers or Razor views unless requested.
- When integrating Vue into existing pages, define a clear mount boundary.
- Avoid direct DOM mutation from Vue unless bridging legacy plugins such as Bootstrap modal or SortableJS.
- If direct DOM usage is required, isolate it in a composable or integration helper.

## Data state convention

Use a predictable state shape:

```js
const loading = ref(false);
const rows = ref([]);
const selectedRows = ref([]);
const errorMessage = ref('');
const search = reactive({});
const paging = reactive({ page: 1, pageSize: 20, sortBy: 'CreateTime', ascending: false });
```

Always handle loading, empty, success, and error states.
