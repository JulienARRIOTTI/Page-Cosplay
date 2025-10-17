<script>
  export let zoomedImage;
  export let closeZoom;
</script>

{#if zoomedImage}
  <div class="zoom-overlay" on:click={closeZoom}>
    <div class="zoom-content">
      <img src={zoomedImage} alt="Image zoomé" />
    </div>
  </div>
{/if}
