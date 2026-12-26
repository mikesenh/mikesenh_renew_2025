<script lang="ts">
    import { resolve } from '$app/paths';
    import type { RouteId } from '$app/types';

    interface Props {
      img_src?: string;
      img_alt?: string;
      title_string?: string;
      link_href?: RouteId;
      extra_string?: string;
    }

    let {
      img_src = '/project/thumbnail.png',
      img_alt = 'Error 418 : Server Refuse to Brew',
      title_string = 'title_string={?}',
      link_href = '/portfolio',
      extra_string = 'extra_string={?}'
    }: Props = $props();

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

<button
  type="button"
  class="group hover:scale-105 transition bg-white p-5 rounded-2xl drop-shadow-xl w-full text-left"
  aria-label={`View details for ${title_string}`}
  onclick={playClickSound}
>
  <div class="flex justify-between">
    <span>
      <p class="text-lg">{extra_string}</p>
      <h2 class="text-2xl font-semibold ">{title_string}</h2>
    </span>
    <a
      href={resolve(link_href)}
      class="transition scale-110 hover:scale-125"
      aria-label={`Go to ${title_string}`}
      onclick={playClickSound}
      onkeydown={(e) => { if (e.key === 'Enter' || e.key === ' ') { playClickSound(); } }}
      tabindex="0"
    >
      <img
        class="transition-color border-greyblack border-[3px] rounded-full p-1 "
        src="/base/icons/upward-arrow.svg"
        alt={`view ${title_string}`}
      />
    </a>
  </div>
  <div class="mb-4"></div>
  <!-- <p class="text-base border-t-[3px] py-3 mt-3 border-appleblue ">
    {desc_string}
  </p> -->
  <a href={resolve(link_href)}>
    <div class="img-click-container transition  hover:scale-100">
      <img
        class="rounded-2xl w-full img-click-image"
        src={img_src}
        alt={img_alt}
      />
    </div>
  </a>
</button>