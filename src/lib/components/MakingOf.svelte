<script>
  export let slide;
  export let zoomImage;
</script>

{#if slide}
  <section class="makingof-section">
    <h3>Fabrication du cosplay : {slide.name}</h3>
    <div class="makingof-carousel">
      {#each slide.makingOf as step, stepIndex}
        <div class="makingof-step">
          <div class="makingof-images">
            {#each step.images as image, imageIndex}
              <img
                src={image}
                alt={`Étape ${stepIndex + 1}, Image ${imageIndex + 1}`}
                on:click={() => zoomImage(image)}
              />
            {/each}
          </div>
          <p class="pre-line">{step.description}</p>
        </div>
      {/each}
    </div>
  </section>
{/if}
