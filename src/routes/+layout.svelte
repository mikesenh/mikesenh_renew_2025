<script lang="ts">
	import '../app.css';
	import favicon from '$lib/assets/favicon.svg';
	import Navbar from '../components/Navbar.svelte';
	import Footer from '../components/Footer.svelte';

	let { children } = $props();

	import { page } from '$app/stores';
	import { derived } from 'svelte/store';
	const hideLayout = derived(page, $page => {
		const path = $page.url.pathname;
		return path === '/' || path === '/thank-you';
	});
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

{#if !$hideLayout}
	<Navbar />
{/if}

{@render children?.()}

{#if !$hideLayout}
	<Footer />
{/if}

<style>
  :global(body) {
    background-color: #f3f4f6; /* Tailwind gray-100 equivalent */
    margin: 0; /* optional, to remove default body margin */
    font-family: 'Jost', sans-serif; /* if you want the font too */
  }
</style>
