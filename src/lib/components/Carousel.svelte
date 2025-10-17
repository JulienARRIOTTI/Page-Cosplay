<script>
  import SlideItem from "./SlideItem.svelte";
  import Thumbnails from "./Thumbnails.svelte";

  export let slides = [];
  export let currentIndex;
  export let next;
  export let prev;
  export let goTo;
  export let showDescription;
  export let zoomImage;
</script>

<section class="carousel-container">
  <div class="slide">
    {#each slides as slide, index}
      <SlideItem
        {slide}
        isActive={index === currentIndex}
        onShowDescription={showDescription}
        onZoom={zoomImage}
      />
    {/each}
  </div>

  <div class="controls">
    <button on:click={prev} class="prev">◀</button>
    <button on:click={next} class="next">▶</button>
  </div>

  <Thumbnails
    {slides}
    {currentIndex}
    onSelect={goTo}
  />
</section>
