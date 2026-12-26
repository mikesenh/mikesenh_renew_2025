<script lang="ts">
	let isOpen = $state(false);

    let logoSrc = $state("/base/machines.webp");
    let sound: HTMLAudioElement | undefined;
    import GlobalMarginX from "./GlobalMarginX.svelte";
    import { page } from '$app/state';
    import { resolve } from '$app/paths';


    // Load the sound file when the window is available
    if (typeof window !== 'undefined') {
      sound = new Audio("/sounds/click.mp3");
    }
  
    // Functions to handle the image hover effects
    function handleMouseOver() {
      logoSrc = "/base/move-machines.webp";
    }
  
    function handleMouseOut() {
      logoSrc = "/base/machines.webp";
    }
  
    // Function to play the click sound
    function playClickSound() {
      if (sound) {
        sound.play();
      }
    }

  </script>

<GlobalMarginX>
<nav class="flex items-center justify-between ">
	<!-- Logo -->
	<div class="text-xl">
        <div class="flex items-center">
      <a
        href={resolve('/')}
        onclick={playClickSound}
        onmouseover={handleMouseOver}
        onmouseout={handleMouseOut}
        onfocus={handleMouseOver}
        onblur={handleMouseOut}
        class="p-0 border-none bg-transparent cursor-pointer h-20 w-auto mr-2 transition-all duration-300 flex items-center"
        aria-label="Home"
      >
        <img 
  src={logoSrc} 
  alt="Logo" 
  class="hidden md:block h-20 w-auto mr-2 transition-all duration-300 pointer-events-none"
/>
      </a>
      <a href={resolve('/')}>
      <span class="text-xl md:text-2xl font-semibold">mikesenh.com</span>
      </a>
    </div>

    </div>

	<!-- Desktop Menu -->
		<div class="hidden lg:flex justify-center gap-6 p-6 mt-2">
        <a href={resolve('/about')} onclick={playClickSound} class={['flex flex-col items-center hover:scale-105 transition active:scale-95 cursor-pointer', { underline: page.url.pathname === '/about' }]}>
            <img
              src="/home/aboutme_icon_1x.webp"
              alt="About Me Icon"
              class="w-16 mb-2 object-contain"
              style="view-transition-name: aboutme-icon;"
            />
            <span class="text-lg font-medium">About Mike</span>
          </a>
        <a href={resolve('/portfolio')} onclick={playClickSound} class={['flex flex-col items-center transition hover:scale-105 active:scale-95', { underline: page.url.pathname === '/portfolio' }]}>
          <img src="/home/portfolio_icon_1x.webp" alt="Portfolio Icon" class="w-16 mb-2 object-contain" />
          <span class="text-lg font-medium">Work/Projects</span>
        </a>
        <!-- <a href="/services" onclick={playClickSound} class:underline={page.url.pathname === '/services'} class="flex flex-col items-center transition hover:scale-105 active:scale-95">
          <img src="/home/services_icon_1x.webp" alt="Services Icon" class="w-16 mb-2 object-contain" />
          <span class="text-lg font-medium">Services/Skills</span>
        </a> -->
        <a href={resolve('/contact')} onclick={playClickSound} class={['flex flex-col items-center transition hover:scale-105 active:scale-95', { underline: page.url.pathname === '/contact' }]}>
          <img src="/home/contact_icon_1x.webp" alt="Contact Icon" class="w-16 mb-2 object-contain" />
          <span class="text-lg font-medium">Contact Me</span>
        </a>
      </div>

	<!-- Hamburger Button (Mobile) -->
  <button
    class="lg:hidden flex flex-col gap-1"
    onclick={() => (isOpen = !isOpen)}
    aria-label="Toggle navigation menu"
  >
    <span class="block w-6 h-0.5 bg-black"></span>
    <span class="block w-6 h-0.5 bg-black"></span>
    <span class="block w-6 h-0.5 bg-black"></span>
  </button>
</nav>

<!-- Mobile Menu -->
{#if isOpen}
	<div class="lg:hidden flex flex-col px-2 space-y-2">
		<a href={resolve('/about')} class="hover:text-gray-300">About Me</a>
		<a href={resolve('/portfolio')} class="hover:text-gray-300">Portfolio</a>
		<!-- <a href="/" class="hover:text-gray-300">Services</a> -->
    <a href={resolve('/contact')} class="hover:text-gray-300">Contact</a>
	</div>
{/if}
</GlobalMarginX>