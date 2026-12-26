<script lang="ts">

	const logoSrc = '/base/mikesenh_logo.webp';
	const logoHoverSrc = '/base/move-mikesenh_logo.webp';
	let imgSrc = $state(logoSrc);

	import GlobalMarginX from '../../components/GlobalMarginX.svelte';

	import Typewriter from 'svelte-typewriter';

	const email = 'mikesenh@gmail.com';
	let copyStatus = $state('');

	async function copyEmail() {
		playClickSound();
		try {
			await navigator.clipboard.writeText(email);
			copyStatus = 'Copied! Talk soon.';
		} catch {
			copyStatus = `Couldn't copy, but here it is: ${email}`;
		}
	}

	let sound: HTMLAudioElement | undefined;

	// Runs only in the browser
	if (typeof window !== 'undefined' && typeof Audio !== 'undefined') {
		sound = new Audio('/sounds/click.mp3');
	}

	function playClickSound(): void {
		if (sound) {
			sound.currentTime = 0;
			void sound.play(); // void to ignore the returned Promise
		}
	}
</script>

<div class="relative overflow-hidden justify-center">
  <!-- Marquee text behind image -->
  <div class="absolute top-1/2 transform  ">
    <p class="marquee text-center md:text-5xl text-3xl mt-3 font-bold select-none">
      while(alive)&#123;&nbsp;<span style="color:#63bc48">eat(goodFood);</span>&nbsp;<span style="color:#039ede;">sleep(onIt);</span>&nbsp;<span style="color:#fab826;">play(forFun);</span>&nbsp;<span style="color:#e13b3f;">create(withLove);&nbsp;</span>&#125;
    </p>
  </div>

<!-- Fully opaque centered image on top -->
<div class="relative flex justify-center">
  <button
  type="button"
  class="p-0 border-none bg-transparent"
  onmouseenter={() => (imgSrc = logoHoverSrc)}
  onmouseleave={() => (imgSrc = logoSrc)}
  onclick={playClickSound}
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

<GlobalMarginX>

	

  <div class="flex flex-col ">
  <!-- Main content -->
  <main class="flex-grow flex flex-col items-center justify-center">

	<!-- Email card -->
	<div class="mx-auto w-full max-w-5xl rounded-xl border-4 border-[#6e6d72] bg-white p-4 shadow-lg">
		<div class="rounded-lg p-4 md:p-6">
			<div class="space-y-6">
  <h1 class="text-2xl font-bold text-neutral-900 sm:text-3xl mb-4">
    <Typewriter mode="loopOnce" cursor={false} element="span">
      <span>Beam Me Your Thoughts:</span>
      <span>Contact Me:</span>
      <span>{email}</span>
    </Typewriter>
    &nbsp;
  </h1>

				<p class="text-lg text-neutral-900">
					The best way to reach me is a plain old email. No forms to fill out and nothing in between:
					your message comes straight to my inbox.
				</p>

				<ul class="space-y-4 text-lg text-neutral-900">
					<li class="flex items-center gap-3">
						<img src="/contact/truck_icon.webp" alt="" class="h-8 w-8 object-contain" />
						<span><b>It comes right to me.</b> I read it and reply to you myself.</span>
					</li>
					<li class="flex items-center gap-3">
						<img src="/contact/name_icon.webp" alt="" class="h-8 w-8 object-contain" />
						<span><b>You keep a copy.</b> Our whole conversation stays in one thread.</span>
					</li>
					<li class="flex items-center gap-3">
						<img src="/contact/bird_icon.webp" alt="" class="h-8 w-8 object-contain" />
						<span><b>Send anything.</b> Attach sketches, files, links, or job details.</span>
					</li>
				</ul>

				<div class="flex flex-col gap-3 sm:flex-row sm:items-center sm:gap-4">
					<button
						type="button"
						onclick={copyEmail}
						class="w-full cursor-pointer rounded-lg border border-neutral-700 px-6 py-3 font-semibold text-neutral-900 transition-colors duration-300 hover:bg-neutral-100 sm:w-auto"
					>
						Copy email address
					</button>
					<p class="min-h-6 font-medium text-neutral-900" role="status">{copyStatus}</p>
				</div>
			</div>
		</div>
	</div>
  </main>
  </div>
</GlobalMarginX>

<div class="relative mt-5 flex h-16 w-full items-center overflow-hidden bg-gray-100">
	<!-- Marquee 2: right to left -->
	<p class="animate-marquee-rtl absolute text-3xl font-bold whitespace-nowrap text-gray-700">
		while(alive)&#123;&nbsp;<span style="color:#63bc48">eat(goodFood);</span>&nbsp;<span
			style="color:#039ede;">sleep(onIt);</span
		>&nbsp;<span style="color:#fab826;">play(forFun);</span>&nbsp;<span style="color:#e13b3f;"
			>create(withLove);&nbsp;</span
		>&#125;
	</p>
</div>

<style>
	/* Left to right */
	@keyframes marquee-ltr {
		0% {
			transform: translateX(-700%);
		}
		100% {
			transform: translateX(700%);
		}
	}

	/* Right to left */
	@keyframes marquee-rtl {
		0% {
			transform: translateX(700%);
		}
		100% {
			transform: translateX(-700%);
		}
	}
	.animate-marquee-rtl {
		display: flex;
		width: max-content;
		animation: marquee-rtl 55s linear infinite;
	}

@keyframes marquee {
    0% { transform: translateX(100%); }
    100% { transform: translateX(-100%); }
  }

  .marquee {
    animation: marquee 20s linear infinite;
    white-space: nowrap;
  }
</style>
