<script>
  export let slide;
  export let isActive = false;
  export let onShowDescription;
  export let onZoom;
</script>

<div class="item {isActive ? 'active' : ''}">
  <div class="zoom-container">
    <img
      src={slide.image}
      alt={slide.name}
      class="zoom-img"
      on:click={() => onZoom(slide.image)}
    />
  </div>

  <div class="caption">{slide.name}</div>

  <button class="description-button" on:click={onShowDescription}>
    Voir la description
  </button>
</div>
