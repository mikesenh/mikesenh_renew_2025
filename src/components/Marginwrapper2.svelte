<script lang="ts">
	import type { Snippet } from 'svelte';

	let { children }: { children?: Snippet } = $props();
</script>

<main class="px-5 sm:mx-5 md:mx-12 lg:mx-16 xl:mx-20 2xl:mx-29">
{@render children?.()}
</main>