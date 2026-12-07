<script lang="ts">
  let { onFileChange }: { onFileChange?: (file: File) => void } = $props();

  function handleFileChange(event: Event) {
    const input = event.currentTarget as HTMLInputElement;
    const file = input.files?.[0];
    if (file) {
      onFileChange?.(file);
    }
    // Allow re-selecting the same file.
    input.value = "";
  }
</script>

<div class="relative w-16 h-16 overflow-hidden transition rounded-xl bg-zinc-100 dark:bg-zinc-900">
  <div
    class="pointer-events-none flex h-full w-full items-center justify-center font-IconFamily text-2xl font-medium text-zinc-400 transition-colors duration-200 hover:text-zinc-500"
  >
    <!-- Plus icon -->
    
  </div>
  <input
    type="file"
    accept="image/*,video/*,.mp4,.mov,.webm,.m4v,.heic,.heif"
    onchange={handleFileChange}
    class="absolute inset-0 w-full h-full opacity-0 cursor-pointer"
    aria-label="Upload background image or video"
  />
</div>
