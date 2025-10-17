<script>
  export let slides = [];
  export let currentIndex;
  export let onSelect;
</script>

<div class="thumbnails">
  {#each slides as slide, index}
    <img
      src={slide.image}
      alt={slide.name}
      class={index === currentIndex ? 'selected' : ''}
      on:click={() => onSelect(index)}
    />
  {/each}
</div>
