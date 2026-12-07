<script lang="ts">
  import { onMount } from "svelte";
  import Button from "@/interface/components/Button.svelte";
  import BrowsePanel from "@/interface/components/communityThemes/BrowsePanel.svelte";
  import MyThemesPanel from "@/interface/components/communityThemes/MyThemesPanel.svelte";
  import ReviewPanel from "@/interface/components/communityThemes/ReviewPanel.svelte";
  import OwnerThemeDetailModal from "@/interface/components/communityThemes/OwnerThemeDetailModal.svelte";
  import { createCommunityThemesState } from "@/interface/hooks/communityThemesState.svelte";

  let { searchTerm }: { searchTerm: string; setSearchTerm?: (term: string) => void } = $props();

  const communityState = createCommunityThemesState(() => searchTerm);
  communityState.bindReactiveLoads();

  onMount(() => communityState.mount());
</script>

<div class="relative flex h-full min-h-0 flex-col overflow-hidden text-zinc-900 dark:text-white">
  <div class="shrink-0 border-b border-zinc-200/60 px-6 py-4 dark:border-zinc-700/50">
    <div class="flex flex-wrap items-center justify-between gap-3">
      <div class="inline-flex rounded-xl border border-zinc-200/80 bg-zinc-100/80 p-1 dark:border-zinc-700/60 dark:bg-zinc-900/50">
        <button
          type="button"
          class="rounded-lg px-4 py-2 text-sm font-medium transition-colors {communityState.innerTab ===
          'browse'
            ? 'bg-white text-zinc-900 shadow-sm dark:bg-zinc-700 dark:text-white'
            : 'text-zinc-600 hover:text-zinc-900 dark:text-zinc-400 dark:hover:text-white'}"
          onclick={() => (communityState.innerTab = "browse")}
        >
          Browse
        </button>
        <button
          type="button"
          class="rounded-lg px-4 py-2 text-sm font-medium transition-colors {communityState.innerTab ===
          'mine'
            ? 'bg-white text-zinc-900 shadow-sm dark:bg-zinc-700 dark:text-white'
            : 'text-zinc-600 hover:text-zinc-900 dark:text-zinc-400 dark:hover:text-white'}"
          onclick={() => (communityState.innerTab = "mine")}
        >
          My themes
        </button>
        {#if communityState.isAdmin}
          <button
            type="button"
            class="rounded-lg px-4 py-2 text-sm font-medium transition-colors {communityState.innerTab ===
            'review'
              ? 'bg-white text-zinc-900 shadow-sm dark:bg-zinc-700 dark:text-white'
              : 'text-zinc-600 hover:text-zinc-900 dark:text-zinc-400 dark:hover:text-white'}"
            onclick={() => (communityState.innerTab = "review")}
          >
            Review queue
          </button>
        {/if}
      </div>
      <Button
        variant="primary"
        text="Create & submit"
        onClick={() =>
          void import("@/seqta/utils/launchPageThemeBuilder").then(({ launchPageThemeBuilder }) =>
            launchPageThemeBuilder(),
          )}
      />
    </div>
    <p class="mt-2 text-sm text-zinc-500 dark:text-zinc-400">
      Community themes are user-submitted and moderated separately from the official theme store.
    </p>
  </div>

  <main
    class="min-h-0 flex-1 overflow-y-auto bg-zinc-50/80 px-6 py-6 dark:bg-zinc-900/40 md:px-8 lg:px-10"
  >
    {#if communityState.innerTab === "browse"}
      <BrowsePanel {communityState} {searchTerm} />
    {:else if communityState.innerTab === "mine"}
      <MyThemesPanel {communityState} />
    {:else if communityState.innerTab === "review"}
      <ReviewPanel {communityState} {searchTerm} />
    {/if}
  </main>

  <OwnerThemeDetailModal {communityState} />
</div>
