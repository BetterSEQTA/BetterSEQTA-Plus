<script lang="ts">
  import { hasEnoughStorageSpace, isIndexedDBSupported, writeData, openDatabase, readAllData, deleteData } from '@/interface/hooks/backgroundDataLoader';
  import Spinner from '../Spinner.svelte';
  import { settingsState } from '@/seqta/utils/listeners/settingsState'
  import { backgroundUpdates } from '@/interface/hooks/backgroundUpdates'
  import { ThemeManager } from '@/plugins/built-in/themes/theme-manager'

  const themeManager = ThemeManager.getInstance();

  type Background = { id: string; category: string; type: string; lowResUrl: string; highResUrl: string; name: string; description: string; featured?: boolean };
  let { searchTerm, selectedCategory, onCategoriesChange }: {
    searchTerm: string;
    selectedCategory: string;
    onCategoriesChange: (categories: string[]) => void;
  } = $props();

  let backgrounds = $state<Background[]>([]);
  let error = $state<string | null>(null);
  let selectedBackground = $state<string | null>(null);
  let isLoading = $state<boolean>(true);
  let savedBackgrounds = $state<string[]>([]);
  let installingBackgrounds = $state<Set<string>>(new Set());
  let debugInfo = $state<string>('');
  let activeTab = $state<'all' | 'installed' | 'photos' | 'videos'>('all');
  let sortBy = $state<'newest' | 'popular' | 'name'>('newest');

  const loadStore = async () => {
    try {
      debugInfo = 'Fetching backgrounds...';
      const response = await fetch('https://raw.githubusercontent.com/BetterSEQTA/BetterSEQTA-Themes/main/store/backgrounds.json');
      if (!response.ok) {
        throw new Error(`HTTP error! status: ${response.status}`);
      }
      const data = await response.json();
      backgrounds = data.backgrounds;
      onCategoriesChange([...new Set(backgrounds.map((background) => background.category))]);
      debugInfo = `Loaded ${backgrounds.length} backgrounds`;
      await loadSavedBackgrounds();
    } catch (e) {
      error = 'Failed to load background store';
      debugInfo = `Error: ${e instanceof Error ? e.message : 'Unknown error'}`;
    } finally {
      isLoading = false;
    }
  };

  async function loadSavedBackgrounds(): Promise<void> {
    try {
      if (!isIndexedDBSupported()) {
        throw new Error("Your browser doesn't support IndexedDB.");
      }
      await openDatabase();
      const data = await readAllData();
      savedBackgrounds = data.map(item => item.id);
    } catch (e) {
      error = e instanceof Error ? e.message : 'Unknown error occurred';
    }
  }

  loadStore();

  let filteredBackgrounds = $derived((() => {
    let filtered = backgrounds;
    
    if (searchTerm.trim()) {
      const q = searchTerm.trim().toLowerCase();
      filtered = backgrounds.filter((bg) =>
        `${bg.name} ${bg.description}`.toLowerCase().includes(q),
      );
    }

    filtered = filtered.filter((bg: Background) => {
      return selectedCategory === 'All' 
        ? true 
        : selectedCategory === 'Featured' 
          ? bg.featured 
          : bg.category === selectedCategory;
    });

    filtered.sort((a: Background, b: Background) => {
      switch (sortBy) {
        case 'name':
          return a.name.localeCompare(b.name);
        case 'newest':
          return -1;
        case 'popular':
          return -1;
        default:
          return 0;
      }
    });

    return filtered;
  })());

  let categories = $derived([...new Set(backgrounds.map(bg => bg.category))]);
  async function saveBackgroundFromUrl(url: string, id: string, fileType: string): Promise<void> {
    try {
      if (!isIndexedDBSupported()) {
        throw new Error("Your browser doesn't support IndexedDB.");
      }

      const response = await fetch(url);
      const blob = await response.blob();
      const hasSpace = await hasEnoughStorageSpace(blob.size);

      if (!hasSpace) {
        throw new Error("Not enough storage space.");
      }

      await writeData(id, fileType, blob);
      savedBackgrounds = [...savedBackgrounds, id];
    } catch (e) {
      error = e instanceof Error ? e.message : 'Unknown error occurred';
    }
  }

  async function deleteBackground(fileId: string): Promise<void> {
    installingBackgrounds = new Set(installingBackgrounds).add(fileId);
    try {
      await deleteData(fileId);
      savedBackgrounds = savedBackgrounds.filter(id => id !== fileId);

      if (selectedBackground === fileId) {
        selectNoBackground();
      }
    } catch (e) {
      error = e instanceof Error ? `Failed to delete background: ${e.message}` : 'Unknown error occurred';
    } finally {
      installingBackgrounds = new Set(installingBackgrounds);
      installingBackgrounds.delete(fileId);
    }
  }

  async function installBackground(background: Background) {
    installingBackgrounds = new Set(installingBackgrounds).add(background.id);
    try {
      await saveBackgroundFromUrl(background.highResUrl, background.id, background.type);
      backgroundUpdates.triggerUpdate();
    } finally {
      installingBackgrounds = new Set(installingBackgrounds);
      installingBackgrounds.delete(background.id);
    }
  }

  async function toggleBackgroundInstallation(background: Background) {
    if (savedBackgrounds.includes(background.id)) {
      await deleteBackground(background.id);
    } else {
      await installBackground(background);
    }
  }
  
  function selectNoBackground() {
    selectedBackground = null;
    themeManager.setTheme('');
  }
</script>

<div class="h-full overflow-auto">
    <!-- Header -->
    <div class="sticky top-0 z-10 border-b border-zinc-200/80 bg-zinc-50/80 p-4 dark:border-zinc-700/60 dark:bg-zinc-900/40">
      <div class="mb-4 flex items-center justify-between">
        <h1 class="text-2xl font-semibold text-zinc-900 dark:text-white">
          Explore backgrounds{searchTerm ? ` — "${searchTerm}"` : ''}
        </h1>
        <div class="flex gap-4 items-center">
          <select 
            bind:value={sortBy} 
            class="p-2 rounded-lg border border-zinc-200 dark:border-zinc-700 dark:bg-zinc-800"
          >
            <option value="newest">Newest</option>
            <option value="name">Name</option>
          </select>
        </div>
      </div>

      <!-- Tabs -->
      <div class="flex gap-2">
        {#each ['All', 'Installed', 'Photos', 'Videos'] as tab}
          <button
            class={`px-4 py-2 text-sm font-medium transition-colors rounded-full
              ${activeTab === tab.toLowerCase() ? 'bg-zinc-100 dark:bg-zinc-800 hover:bg-zinc-200 dark:hover:bg-zinc-700' : 
                'bg-zinc-100 dark:bg-transparent dark:outline-solid dark:outline-zinc-700 hover:bg-zinc-200 dark:hover:bg-zinc-700/20'}`}
            onclick={() => activeTab = tab.toLowerCase() as typeof activeTab}
          >
            {tab}
          </button>
        {/each}
      </div>
    </div>

    <!-- Background Grid -->
    <div class="p-4">
      {#if isLoading}
        <div class="grid grid-cols-1 gap-4 sm:grid-cols-2 lg:grid-cols-3">
          {#each Array(9) as _}
            <div class="animate-pulse overflow-hidden rounded-xl border border-zinc-200/80 bg-white dark:border-zinc-700/60 dark:bg-zinc-800">
              <div class="h-48 bg-zinc-200 dark:bg-zinc-700"></div>
              <div class="space-y-2 p-4">
                <div class="h-4 w-2/3 rounded bg-zinc-200 dark:bg-zinc-700"></div>
                <div class="h-3 w-1/2 rounded bg-zinc-200 dark:bg-zinc-700"></div>
              </div>
            </div>
          {/each}
        </div>
      {:else if error}
        <div class="p-4 text-red-500 bg-red-100 rounded-lg">
          Error: {error}
        </div>
      {:else}
        <div class="grid grid-cols-1 gap-4 sm:grid-cols-2 lg:grid-cols-3">
          {#each filteredBackgrounds.filter((bg: Background) => {
            if (activeTab === 'installed') return savedBackgrounds.includes(bg.id);
            if (activeTab === 'photos') return bg.type === 'image';
            if (activeTab === 'videos') return bg.type !== 'image';
            return true;
          }) as background (background.id)}
            <div
              class="group relative cursor-pointer overflow-hidden rounded-xl border border-zinc-200/80 bg-white shadow-sm transition-all duration-200 hover:scale-[1.02] dark:border-zinc-700/60 dark:bg-zinc-800"
              onclick={() => toggleBackgroundInstallation(background)}
              onkeydown={(event) => {
                if (event.key === 'Enter' || event.key === ' ') {
                  toggleBackgroundInstallation(background);
                }
              }}
              role="button"
              tabindex="0"
            >
              {#if background.type === 'image'}
                <img src={background.lowResUrl} alt={background.name} class="h-48 w-full object-cover transition-transform duration-200 group-hover:scale-[1.02]" />
              {:else}
                <video src={background.lowResUrl} class="object-cover w-full h-48" muted loop autoplay></video>
              {/if}
              <div class={`absolute inset-0 flex items-center justify-center bg-black/50 opacity-0 transition-opacity duration-200 group-hover:opacity-100 ${installingBackgrounds.has(background.id) ? 'opacity-100' : ''}`}>
                {#if installingBackgrounds.has(background.id)}
                  <Spinner />
                {:else if savedBackgrounds.includes(background.id)}
                  <span class="flex items-center text-white">
                    <span class="mr-2 text-2xl not-italic font-IconFamily" aria-hidden="true">&#xed2c;</span>
                    <span class="text-sm font-semibold">Remove</span>
                  </span>
                {:else}
                  <span class="flex items-center text-white">
                    <span class="mr-2 text-2xl not-italic font-IconFamily" aria-hidden="true">&#xea9a;</span>
                    <span class="text-sm font-semibold">Install</span>
                  </span>
                {/if}
              </div>
            </div>
          {/each}
        </div>
      {/if}
    </div>
</div>

{#if settingsState.devMode}
  <div class="p-4 mt-8 rounded-sm bg-zinc-100 dark:bg-zinc-800">
    <h3 class="mb-2 text-sm font-medium text-zinc-600 dark:text-zinc-400">Debug info</h3>
    <p>{debugInfo}</p>
    <p>Total backgrounds: {backgrounds.length}</p>
    <p>Categories: {categories.join(', ') || '<empty>'}</p>
    <p>Active Tab: {activeTab}</p>
    <p>Selected Category: {selectedCategory}</p>
  </div>
{/if}
