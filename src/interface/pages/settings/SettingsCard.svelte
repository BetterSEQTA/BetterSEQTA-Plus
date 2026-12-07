<script lang="ts">
  import type { Snippet } from "svelte";

  let { class: className = "", children }: { class?: string; children: Snippet } = $props();
</script>

<div class="border-none">
  <div
    class="my-1 rounded-xl border border-zinc-200/80 bg-white p-1 shadow-sm dark:border-zinc-700/60 dark:bg-zinc-900/40 {className}"
  >
    {@render children()}
  </div>
</div>
