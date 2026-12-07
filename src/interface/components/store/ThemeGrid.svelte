<script lang="ts">
  import type { Theme } from "@/interface/types/theme";
  import ThemeCard from "./ThemeCard.svelte";

  let {
    themes,
    searchTerm,
    setDisplayTheme,
    toggleFavorite,
    isLoggedIn,
    onRequestSignIn,
    allStoreThemeRows,
    installedThemeIds = [],
    variant = "official",
  }: {
    themes: Theme[];
    searchTerm: string;
    setDisplayTheme: (theme: Theme) => void;
    toggleFavorite: (theme: Theme) => void;
    isLoggedIn: boolean;
    onRequestSignIn?: () => void;
    /** Raw API list (includes `slave` rows) for master download aggregation */
    allStoreThemeRows?: Theme[];
    installedThemeIds?: string[];
    variant?: "official" | "community";
  } = $props();

  let filteredThemes = $derived(
    themes.filter((theme: Theme) => {
      const q = searchTerm.toLowerCase();
      const name = (theme.name ?? "").toLowerCase();
      const description = (theme.description ?? "").toLowerCase();
      return name.includes(q) || description.includes(q);
    }),
  );

  const isCommunity = $derived(variant === "community");
</script>

<div class="relative">
  {#if filteredThemes.length > 0}
    <div class="mx-auto grid grid-cols-1 gap-4 py-6 sm:grid-cols-2 lg:grid-cols-3">
      {#each filteredThemes as theme (theme.id)}
        <ThemeCard
          {theme}
          onClick={() => setDisplayTheme(theme)}
          {toggleFavorite}
          {isLoggedIn}
          {onRequestSignIn}
          {allStoreThemeRows}
          {installedThemeIds}
          {variant}
        />
      {/each}
    </div>
  {:else if isCommunity}
    <div class="mx-auto max-w-md py-24 text-center text-zinc-500 dark:text-zinc-400">
      <p class="text-lg font-medium text-zinc-900 dark:text-white">
        {searchTerm.trim() ? "No themes match your search" : "No community themes yet"}
      </p>
      <p class="mt-2 text-sm">
        {searchTerm.trim()
          ? "Try a different search or clear the box."
          : "Approved submissions show up here. Use Create & submit above to share yours."}
      </p>
    </div>
  {:else}
    <div class="absolute top-0 flex h-96 w-full flex-col items-center justify-center text-center">
      <h1 class="mt-4 text-2xl font-semibold text-zinc-900 dark:text-zinc-100 sm:text-3xl">
        No themes match that search
      </h1>
      <p class="mt-4 text-base leading-relaxed text-zinc-600 dark:text-zinc-300">
        Try another name or keyword, or create a theme and share it with the community
      </p>
      <a
        href="https://docs.betterseqta.org/theme-creation/"
        class="mt-4 inline-block cursor-pointer rounded-lg bg-zinc-200/80 px-4 py-2 text-sm font-medium text-zinc-900 transition-all duration-200 hover:scale-[1.02] dark:bg-zinc-800 dark:text-white dark:hover:bg-zinc-700"
      >
        Theme creation guide
      </a>
    </div>
  {/if}
</div>
