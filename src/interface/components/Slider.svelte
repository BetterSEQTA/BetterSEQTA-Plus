<script lang="ts">
  let {
    state = $bindable(),
    onChange,
    min = 0,
    max = 100,
    step = 1,
  }: {
    state: number;
    onChange: (value: number) => void;
    min?: number;
    max?: number;
    step?: number;
  } = $props();
  let percentage = $derived(((state - min) / (max - min)) * 100);
</script>

<div class="relative w-full min-w-0">
  <input
    type="range"
    {min}
    {max}
    {step}
    bind:value={state}
    style={`background: linear-gradient(to right, #52525b 0%, #52525b ${percentage}%, #e4e4e7 ${percentage}%)`}
    oninput={(e) => onChange(Number(e.currentTarget.value))}
    onchange={(e) => onChange(Number(e.currentTarget.value))}
    class="w-full h-1 rounded-full appearance-none cursor-pointer slider"
  />
</div>

<style>
  .slider::-webkit-slider-thumb {
    -webkit-appearance: none;
    width: 24px;
    height: 24px;
    box-shadow: 0 1px 2px rgba(0, 0, 0, 0.12);
    background: white;
    border: 1px solid #e4e4e7;
    cursor: pointer;
    border-radius: 50%;
  }

  .slider::-moz-range-thumb {
    width: 24px;
    height: 24px;
    box-shadow: 0 1px 2px rgba(0, 0, 0, 0.12);
    background: white;
    border: 1px solid #e4e4e7;
    cursor: pointer;
    border-radius: 50%;
  }
</style>
