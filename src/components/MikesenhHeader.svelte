<script lang="ts">
import { goto } from '$app/navigation';

import Typewriter from "svelte-typewriter";
let imgSrc = "/base/machines.webp";
const hoverSrc = "/base/move-machines.webp"; // this is the hover version
const defaultSrc = "/base/machines.webp";
let sound: HTMLAudioElement | undefined;

// Runs only in the browser
if (typeof window !== "undefined" && typeof Audio !== "undefined") {
	sound = new Audio("/sounds/click.mp3");
}

export function playClickSound(): void {
	if (sound) {
		sound.currentTime = 0;
		void sound.play(); // void to ignore the returned Promise
	}
}

  let fact = "Please, click on the image above to receive a random fact about software, computers or internet";

  function handleMouseOver() {
    imgSrc = hoverSrc;
  }

  function handleMouseOut() {
    imgSrc = defaultSrc;
  }

  let isFocused = false;

  function onFocus() {
    isFocused = true;
  }

  function onBlur() {
    isFocused = false;
  }

  const errorMessages: Record<number, string> = {
    400: 'Bad Request',
    401: 'Unauthorized',
    403: 'Forbidden',
    404: 'Page Not Found',
    405: 'Method Not Allowed',
    408: 'Request Timeout',
    429: 'Too Many Requests',
    500: 'Internal Server Error',
    502: 'Bad Gateway',
    503: 'Service Unavailable',
    504: 'Gateway Timeout'
  };

  function changeFact() {
    const randomNumber = Math.floor(Math.random() * 15) + 1;

    switch (randomNumber) {
      case 1: fact = "<b>Cunningham's Law</b> - the best way to get the right answer on the internet is not to ask a question; it's to post the wrong answer."; break;
      case 2: fact = "<b>Moore's Law</b> - The number of transistors on a microchip doubles every 18–24 months."; break;
      case 3: fact = "<b>Metcalfe's Law</b> - The value of a network is proportional to the square of its users."; break;
      case 4: fact = "<b>Reed's Law</b> - Large networks grow in utility exponentially due to sub-groups."; break;
      case 5: fact = "<b>Zipf's Law</b> - A few items in any dataset are vastly more frequent than the rest."; break;
      case 6: fact = "<b>Parkinson's Law</b> - Work expands to fill the time available for completion."; break;
      case 7: fact = "<b>Dunbar's Number</b> - People can maintain about 150 stable relationships."; break;
      case 8: fact = "<b>Law of Diminishing Utility</b> - The more you have, the less value each additional one brings."; break;
      case 9: fact = "<b>Amara's Law</b> - We overestimate tech in the short term and underestimate it in the long."; break;
      case 10: fact = "<b>Law of Requisite Variety</b> - Control is proportional to system diversity."; break;
      case 11: fact = "<b>Law of Unintended Consequences</b> - Every action has unexpected effects."; break;
      case 12: fact = "<b>Conservation of Complexity</b> - Complexity never disappears, only moves."; break;
      case 13: fact = "<b>Iron Law of Oligarchy</b> - Power tends to concentrate in small groups."; break;
      case 14: fact = "<b>Network Effect</b> - The more people use it, the more valuable it becomes."; break;
      case 15: fact = "<b>Halo Effect</b> - Good impressions in one area affect others."; break;
    }
  }

  function handleClick() {
    if (sound) {
      sound.currentTime = 0;
      sound.play();
    }

    changeFact();
  }
</script>


<div class="flex flex-col ">
  <!-- Main content -->
  <main class="flex-grow flex flex-col items-center justify-center">
<div class="relative w-screen overflow-hidden justify-center  ">
  <!-- Marquee text behind image -->
  <div class="absolute top-1/2 w-full transform -translate-y-1/2 z-0">
    <p class="marquee text-center md:text-5xl text-3xl mt-3 font-bold select-none">
      while(alive)&#123;&nbsp;<span style="color:#63bc48">eat(goodFood);</span>&nbsp;<span style="color:#039ede;">sleep(onIt);</span>&nbsp;<span style="color:#fab826;">play(forFun);</span>&nbsp;<span style="color:#e13b3f;">create(withLove);&nbsp;</span>&#125;
    </p>
  </div>

<!-- Fully opaque centered image on top -->
<div class="relative flex justify-center">
  <button
    type="button"
    on:click={playClickSound}
    class="px-5 my-5 sm:h-48 md:h-64 hover:scale-105 transition active:scale-95 select-none bg-transparent border-none p-0 m-0 focus:outline-none"
    on:mouseenter={handleMouseOver}
          on:mouseleave={handleMouseOut}
          on:click={handleClick}
          on:focus={onFocus}
          on:blur={onBlur}
    aria-label="Play click sound"
    style="background: none; border: none;"
  >
    <img
      width="762"
      height="256"
      src="/base/move-machines.webp"
      alt="Machines"
      class="pointer-events-none select-none"
      draggable="false"
    />
  </button>
</div>
</div>
<div class="h-24">
  <p class="text-2xl mx-5 mt-6 sm:mx-20 text-center"> {@html fact} </p>
  ‎ ‎
  <Typewriter mode="loopOnce" cursor={false} element="span">
     
  </Typewriter>
  <p class="text-center text-xl mb-5 select-none ">
    ‎ ‎
    <Typewriter mode="loopOnce" cursor={false} delay={12000} element="span">

    </Typewriter>
  </p>
</div>

</main>

</div>



<style>
  @keyframes marquee {
    0% { transform: translateX(100%); }
    100% { transform: translateX(-100%); }
  }

  .marquee {
    animation: marquee 20s linear infinite;
    white-space: nowrap;
  }
</style>
