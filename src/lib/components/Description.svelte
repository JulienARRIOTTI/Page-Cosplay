<script>
  export let slide;
  export let showMakingOf;
</script>

<section class="description-section">
  {#if slide}
    <h2>{slide.name}</h2>
    <p>{slide.description}</p>
    {#if slide.makingOf && slide.makingOf.length > 0}
      <button class="makingof-button" on:click={showMakingOf}>
        Voir la fabrication
      </button>
    {/if}
  {/if}
</section>
