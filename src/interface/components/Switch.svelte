<script lang="ts">
  import { onMount } from "svelte";
  import { standalone } from "../utils/standalone.svelte";
  import { fullMotionEffectsEnabled } from "@/seqta/utils/performanceMode";

  let { state: checked, onChange }: { state: boolean; onChange: (newState: boolean) => void } =
    $props();

  let motionReady = $state(false);
  onMount(() => {
    // Paint the hydrated position before enabling transitions for later toggles.
    let frame = requestAnimationFrame(() => {
      frame = requestAnimationFrame(() => {
        motionReady = true;
      });
    });
    return () => cancelAnimationFrame(frame);
  });

  const knobX = $derived(checked ? (standalone.standalone ? 24 : 20) : 0);
</script>

<div
  class="flex w-14 cursor-pointer select-none rounded-full border p-1 transition-colors duration-200 {checked
    ? 'border-emerald-600 bg-emerald-600'
    : 'border-zinc-200 bg-zinc-200 dark:border-zinc-600 dark:bg-zinc-700'}"
  onclick={() => onChange(!checked)}
  onkeydown={(e) => e.key === "Enter" && onChange(!checked)}
  role="switch"
  aria-checked={checked}
  tabindex="0"
>
  <div
    class="h-6 w-6 rounded-full bg-white shadow-sm transition-transform duration-200 dark:bg-zinc-50"
    style={`transform: translateX(${knobX}px); transition-duration: ${motionReady && fullMotionEffectsEnabled() ? 200 : 0}ms`}
  ></div>
</div>

<style>
  @media (prefers-reduced-motion: reduce) {
    [role="switch"] > div {
      transition: none !important;
    }
  }
</style>
