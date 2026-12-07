<script lang="ts">
  import HighlightedText from '../../utils/HighlightedText.svelte';
  import type { IndexItem } from '../../indexing/types';
  import type { FuseResultMatch } from '../../core/types';

  let {
    item,
    isSelected,
    searchTerm,
    matches,
    onclick,
  }: {
    item: IndexItem;
    isSelected: boolean;
    searchTerm: string;
    matches: readonly FuseResultMatch[] | undefined;
    onclick: (() => void) | undefined;
  } = $props();
</script>

<button
  class="w-full flex flex-col px-2 py-1.5 rounded-lg select-none cursor-pointer group transition-colors duration-100 ring-0 dark:ring-zinc-600/50
  {isSelected ? 'bg-zinc-900/5 dark:bg-white/10 text-zinc-900 dark:text-white dark:ring-[1px] dark:shadow-sm' : 'hover:bg-zinc-500/5 dark:hover:bg-white/5 text-zinc-800 dark:text-zinc-200'}"
  onclick={onclick}
>
  <div class="flex items-center w-full">
    <div class="search-result-icon {item.metadata.isActive ? 'opacity-100' : 'opacity-80'}">
      {item.metadata?.type === 'assessments' ? '\ueac3' : '\ueb4d'}
    </div>
    <span class="ml-3 truncate text-sm {item.metadata.isActive ? 'opacity-100' : 'opacity-70'}">
      <HighlightedText text={item.text} term={searchTerm} matches={matches} />
    </span>
    <span class="flex-none ml-auto text-xs text-zinc-500 dark:text-zinc-400 {item.metadata.isActive ? 'opacity-100' : 'opacity-70'}">
      {item.metadata?.subjectCode}
    </span>
  </div>
  {#if item.content}
    <div class="mt-1 ml-12 text-sm text-zinc-600 dark:text-zinc-400 line-clamp-2 text-start">
      <HighlightedText text={item.content} term={searchTerm} matches={matches} />
    </div>
  {/if}
</button> 