<script>
  import './app.css';

  import Header from './lib/components/Header.svelte';
  import Carousel from './lib/components/Carousel.svelte';
  import Description from './lib/components/Description.svelte';
  import MakingOf from './lib/components/MakingOf.svelte';
  import ZoomOverlay from './lib/components/ZoomOverlay.svelte';
  import { slides } from './data/slides.js';

  let currentIndex = 0;
  let zoomedImage = null;
  let viewMode = "none"; 

  function next() {
    currentIndex = (currentIndex + 1) % slides.length;
  }

  function prev() {
    currentIndex = (currentIndex - 1 + slides.length) % slides.length;
  }

  function goTo(index) {
    currentIndex = index;
  }

  function showDescription() {
    viewMode = "description";
  }

  function showMakingOf() {
    viewMode = "makingOf";
  }

  function zoomImage(url) {
    zoomedImage = url;
  }

  function closeZoom() {
    zoomedImage = null;
  }
</script>

<Header />

<main>
  <Carousel
    {slides}
    {currentIndex}
    {next}
    {prev}
    {goTo}
    showDescription={showDescription}
    {zoomImage}
  />

  {#if viewMode === "description"}
    <Description
      slide={slides[currentIndex]}
      {showMakingOf}
    />
  {/if}

  {#if viewMode === "makingOf"}
    <MakingOf
      slide={slides[currentIndex]}
      {zoomImage}
    />
  {/if}

  <ZoomOverlay {zoomedImage} {closeZoom} />
</main>
