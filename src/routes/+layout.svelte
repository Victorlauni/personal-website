<script lang="ts">
	import '../app.css';
	import favicon from '$lib/assets/favicon.svg';
	import Navbar from '$lib/components/navbar.svelte';
	import { theme } from '$lib/store';

	let { children } = $props();

	$effect(() => {
		if (typeof document !== 'undefined') {
			if ($theme === 'dark') {
				document.documentElement.classList.add('dark');
				document.documentElement.classList.remove('light');
			} else {
				document.documentElement.classList.remove('dark');
				document.documentElement.classList.add('light');
			}
		}
	});
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<Navbar />
<div class="xs:px-4 container mx-auto mb-8 px-4 sm:px-6 lg:px-8">
	{@render children?.()}
</div>
