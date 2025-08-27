<script lang="ts">
    import Typewriter from 'svelte-typewriter';
    import Navbar from '../../components/Navbar.svelte';
    import Footer from '../../components/Footer.svelte';
  let imgSrc = "base/mikesenh_logo.webp";

  function handleMouseEnter() {
    imgSrc = "base/move-mikesenh_logo.webp";
  }

  function handleMouseLeave() {
    imgSrc = "base/mikesenh_logo.webp";
  }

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

let fact = "Thanks! You’ve officially made it onto my “very important humans” list 🎉";

 function changeFact() {
    const randomNumber = Math.floor(Math.random() * 5) + 1;

    switch (randomNumber) {
      case 1: fact = "<span>Thanks! You just earned a virtual cookie 🍪</span>"; break;
      case 2: fact = "<span>Thanks! Keep your eyes peeled, we’ll reach out!</span>"; break;
      case 3: fact = "<span>Got it! Talk soon, and take care!</span>"; break;
      case 4: fact = "<span>I got your message! Hold tight while I do some magic ✨⚡</span>"; break;
      case 5: fact = "<span>Thanks! You’ve officially made it onto my “very important humans” list 🎉</span>"; break;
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

<div class="h-screen flex flex-col justify-between">
	<Navbar />
	<div>
		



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
  class="p-0 border-none bg-transparent"
  on:mouseenter={handleMouseEnter}
  on:mouseleave={handleMouseLeave}
  on:click={playClickSound}
  on:click={handleClick}
  aria-label="Logo"
>
  <img
    src={imgSrc}
    alt=""
    class="px-5 my-5 cursor-pointer sm:h-48 md:h-64 hover:scale-105 transition active:scale-95 select-none bg-transparent border-none p-0 m-0 focus:outline-none"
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
  
  </p>
</div>

</main>

</div>

	</div>
	<Footer />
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
