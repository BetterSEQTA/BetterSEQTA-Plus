<script lang="ts">
  let {
    onClick,
    text,
    disabled = false,
    variant = "secondary",
    icon,
    class: className = "",
  }: {
    onClick: () => void;
    text: string;
    disabled?: boolean;
    variant?: "primary" | "secondary" | "ghost";
    icon?: string;
    class?: string;
  } = $props();

  const variants = {
    primary:
      "border-transparent bg-zinc-900 text-white enabled:hover:bg-zinc-800 dark:bg-zinc-100 dark:text-zinc-900",
    secondary:
      "border-zinc-200/80 bg-zinc-100 text-zinc-900 dark:border-zinc-700/80 dark:bg-zinc-800 dark:text-zinc-100",
    ghost: "border-transparent bg-transparent",
  };
</script>

<button
  type="button"
  onclick={onClick}
  {disabled}
  class="inline-flex items-center justify-center gap-1.5 rounded-lg border px-4 py-2 text-sm font-medium transition enabled:active:scale-[0.96] disabled:opacity-50 {variants[
    variant
  ]} {className}"
>
  {#if icon}<span class="font-IconFamily text-base" aria-hidden="true">{icon}</span>{/if}
  {text}
</button>
