<script lang="ts">
  let { items = [
    { question: 'Question 1', answer: 'Answer 1' },
    { question: 'Question 2', answer: 'Answer 2' },
    { question: 'Question 3', answer: 'Answer 3' }
    // Add as many as you like
  ] }: { items?: { question: string; answer: string }[] } = $props();

  let openIndex = $state<number | null>(null);

  // const clickSound = new Audio('sounds/click.mp3');

  function toggleItem(index: number) {
    // clickSound.currentTime = 0;
    // clickSound.play();

    openIndex = openIndex === index ? null : index;
  }

  let sound: HTMLAudioElement | undefined;

// Runs only in the browser
if (typeof window !== "undefined" && typeof Audio !== "undefined") {
	sound = new Audio("/sounds/click.mp3");
}

function playClickSound(): void {
	if (sound) {
		sound.currentTime = 0;
		void sound.play(); // void to ignore the returned Promise
	}
}
</script>

{#each items as item, index (index)}
  <button type="button" class="item cursor-pointer p-3 border-b w-full text-left focus:outline-none" onclick={() => {
      playClickSound();  // play sound
      toggleItem(index); // toggle accordion
    }} aria-controls={`accordion-panel-${index}`}>
    <h3 class={`flex justify-between text-xl mx-2 ${openIndex === index ? 'font-semibold' : ''}`}>
      {item.question}
      <span class="w-36 my-auto">
        <img 
          src={`/base/${openIndex === index ? 'option_on' : 'option_off'}.webp`} 
          alt="rainbow color showing on button">
      </span>
    </h3>
  </button>
  {#if openIndex === index}
    <p id={`accordion-panel-${index}`} class="mx-5 text-lg my-2">{item.answer}</p>
  {/if}
{/each}

<style>
  .item {
    border-color: #d3d4d6;
  }

  .item:last-child {
    border-bottom: none;
  }
</style>
