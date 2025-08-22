<script>
	import MikesenhHeader from '../components/MikesenhHeader.svelte';
	import { onMount } from 'svelte';
	let audio;

    import Navbar from '../components/Navbar.svelte';
	import Footer from '../components/Footer.svelte';

	onMount(() => {
		audio = new Audio('/sounds/MSW_95_Startup_Sound.mp3');
		audio.volume = 0.03; // Lower volume if you want
		audio.play().catch((err) => {
			console.warn('Autoplay blocked:', err);
		});
	});
</script>

		<div class="h-screen flex flex-col justify-between">
	<Navbar />
	<div>
		<MikesenhHeader />
	</div>
	<Footer />
</div>
