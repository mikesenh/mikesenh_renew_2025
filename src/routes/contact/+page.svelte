<script lang="ts">

    let imgSrc = "base/mikesenh_logo.webp";

  function handleMouseEnter() {
    imgSrc = "base/mikesenh_logo.webp";
  }

  function handleMouseLeave() {
    imgSrc = "base/mikesenh_logo.webp";
  }
	import GlobalMarginX from '../../components/GlobalMarginX.svelte';

	import Typewriter from 'svelte-typewriter';

	// Declare fact variable for use in template and functions
	let fact: string =
		'Please, click on the image above to receive a random fact about software, computers or internet';

	import { goto } from '$app/navigation';

	async function handleSubmit(event: Event) {
		event.preventDefault();
		const form = event.target as HTMLFormElement;
		const data = new FormData(form);

		// Send to FormSubmit
		const response = await fetch('https://formsubmit.co/a52a1ed3f72d173f9daf710adeccbd1e', {
			method: 'POST',
			body: data
		});

		if (response.ok) {
			// Redirect to SvelteKit thank-you page
			goto('/thank-you');
		} else {
			alert('There was an error sending your message.');
		}
	}

	// Add a handleClick function (currently does nothing, customize as needed)
	function handleClick() {
		// Example: show an alert or fetch a random fact
		// alert('Image clicked!');
	}

	let sound: HTMLAudioElement | undefined;

	// Runs only in the browser
	if (typeof window !== 'undefined' && typeof Audio !== 'undefined') {
		sound = new Audio('/sounds/click.mp3');
	}

	export function playClickSound(): void {
		if (sound) {
			sound.currentTime = 0;
			void sound.play(); // void to ignore the returned Promise
		}
	}
</script>

<GlobalMarginX>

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
  
  on:click={handleClick}
  aria-label="Logo"
>
  <img
    src={imgSrc}
    alt=""
    class="px-5 my-5 sm:h-48 md:h-64 transition select-none bg-transparent border-none p-0 m-0 focus:outline-none"
    draggable="false"
  />
</button>
</div>
</div>
	<button
		type="button"
		on:click={playClickSound}
		class="mx-auto block cursor-pointer border-none bg-transparent p-0 transition focus:outline-none "
		aria-label="Get a random software fact"
	>
		
	</button>
	<!-- Contact Form Container -->
	<div class="mx-auto w-full max-w-5xl rounded-xl border-4 border-[#6e6d72] bg-white p-4 shadow-lg">
		<div class="rounded-lg p-4 md:p-6">
			<form on:submit={handleSubmit} class="space-y-6">
				<!-- Title -->


  <h1 class="text-2xl font-bold text-[#6f6e72] sm:text-3xl mb-4">
    <Typewriter mode="loopOnce" cursor={false} element="span">
      <span>Beam Me Your Thoughts:</span>
      <span>Contact Me:</span>
      <span>Your Message → My Inbox:</span>
    </Typewriter>
    &nbsp;
  </h1>

  <!-- Icon on the right (hidden on mobile) -->
  

				<!-- Name + Email Grid -->
				<div class="grid grid-cols-1 gap-4 md:grid-cols-2">
					<!-- Name -->
					<div class="flex flex-col">
						<label
							for="contact-name"
							class="mb-1 flex items-center gap-1 text-sm font-medium text-gray-500"
						>
							<img src="/contact/name_icon.webp" alt="Name Icon" class="h-6 w-6" />
							Full Name
						</label>
						<input
							id="contact-name"
							type="text"
							name="name"
							placeholder="Full Name"
							required
							class="w-full rounded-lg border border-neutral-700 bg-white px-4 py-3 focus:ring-2 focus:ring-neutral-700 focus:outline-none"
						/>
					</div>

					<!-- Email -->
					<div class="flex flex-col">
						<label
							for="contact-email"
							class="mb-1 flex items-center gap-1 text-sm font-medium text-gray-500"
						>
							<img src="/contact/truck_icon.webp" alt="Email Icon" class="h-6 w-6" />
							Email Address
						</label>
						<input
							id="contact-email"
							type="email"
							name="email"
							placeholder="Email Address"
							required
							class="w-full rounded-lg border border-neutral-700 bg-white px-4 py-3 focus:ring-2 focus:ring-neutral-700 focus:outline-none"
						/>
					</div>
				</div>

				<!-- Message -->
				<div class="flex flex-col">
					<label
						for="contact-message"
						class="mb-1 flex items-center gap-1 text-sm font-medium text-neutral-700"
					>
						<img src="/contact/bird_icon.webp" alt="Message Icon" class="h-6 w-6" />
						Message
					</label>
					<textarea
						id="contact-message"
						name="message"
						rows="6"
						placeholder="Your Message"
						required
						class="w-full resize-y rounded-lg border border-neutral-700 bg-white px-4 py-3 focus:ring-2 focus:ring-neutral-700 focus:outline-none"
					></textarea>
				</div>

				<!-- Hidden -->
				<input type="hidden" name="_captcha" value="false" />

				<!-- Submit Button -->
				<button
					type="submit"
					class="w-full cursor-pointer rounded-lg bg-neutral-700 py-3 font-semibold text-white shadow-md transition-colors duration-300 hover:bg-[#df3c3f]"
				>
					Notify Me / Request / Message
				</button>
			</form>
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
