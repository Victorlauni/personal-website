<script lang="ts">
	import { theme } from '$lib/store';
	import { resolve } from '$app/paths';
	import { fade } from 'svelte/transition';
	import type { Pathname } from '$app/types';
	import type { RouteId } from '$app/types';
	let open = $state(false);
	const sitemaps: { name: string; href: Pathname | RouteId }[] = [
		{ name: '/Home', href: '/' },
		{ name: '/About', href: '/about' },
		{ name: '/Projects', href: '/projects' },
		{ name: '/Blog', href: '/blog' }
	];

	function toggleTheme() {
		theme.update((currentTheme) => (currentTheme === 'light' ? 'dark' : 'light'));
	}
</script>

<nav class="font-mono">
	<div class="container mx-auto flex h-16 items-center justify-end px-4 sm:px-6 lg:px-8">
		<!-- Mobile menu button (visible on small screens) -->
		<button
			class="mr-2 rounded-md p-2 text-gray-600 hover:bg-gray-200 sm:hidden dark:text-gray-300 dark:hover:bg-gray-700"
			onclick={() => (open = !open)}
			aria-label="Toggle navigation"
		>
			<svg
				xmlns="http://www.w3.org/2000/svg"
				class="h-6 w-6"
				fill="none"
				viewBox="0 0 24 24"
				stroke="currentColor"
			>
				{#if open}
					<path
						stroke-linecap="round"
						stroke-linejoin="round"
						stroke-width="2"
						d="M6 18L18 6M6 6l12 12"
					/>
				{:else}
					<path
						stroke-linecap="round"
						stroke-linejoin="round"
						stroke-width="2"
						d="M4 8h16M4 16h16"
					/>
				{/if}
			</svg>
		</button>

		<!-- Mobile menu (collapsible) -->
		{#if open}
			<div
				class="navbar-mobile absolute top-16 left-0 z-50 flex w-full flex-col items-center justify-center gap-4 bg-sky-50 shadow-md sm:hidden dark:bg-gray-900"
				in:fade={{ duration: 100 }}
				out:fade={{ duration: 100 }}
			>
				{#each sitemaps as item (item.name)}
					<a
						href={resolve(item.href)}
						class="block px-4 py-3 text-base text-gray-700 hover:bg-gray-200 dark:text-gray-300 dark:hover:bg-gray-700"
						>{item.name}</a
					>
				{/each}
			</div>
		{/if}

		<!-- Desktop menu -->
		<div class="hidden sm:flex">
			{#each sitemaps as item (item.name)}
				<a
					href={resolve(item.href)}
					class="mx-2 rounded-md px-3 py-2 text-gray-700 hover:bg-gray-200 dark:text-gray-300 dark:hover:bg-gray-700"
					>{item.name}</a
				>
			{/each}
		</div>

		<div class="flex items-center space-x-4">
			<button
				class="rounded-md p-2 text-gray-600 hover:bg-gray-200 dark:text-gray-300 dark:hover:bg-gray-700"
				onclick={toggleTheme}
			>
				{#if $theme === 'light'}
					<svg
						xmlns="http://www.w3.org/2000/svg"
						width="24"
						height="24"
						viewBox="0 0 24 24"
						fill="none"
						stroke="currentColor"
						stroke-width="2"
						stroke-linecap="round"
						stroke-linejoin="round"
						class="lucide lucide-moon"><path d="M12 3a6 6 0 0 0 9 9 9 9 0 1 1-9-9Z" /></svg
					>
				{:else}
					<svg
						xmlns="http://www.w3.org/2000/svg"
						width="24"
						height="24"
						viewBox="0 0 24 24"
						fill="none"
						stroke="currentColor"
						stroke-width="2"
						stroke-linecap="round"
						stroke-linejoin="round"
						class="lucide lucide-sun"
						><circle cx="12" cy="12" r="4" /><path d="M12 2v2" /><path d="M12 20v2" /><path
							d="m4.93 4.93 1.41 1.41"
						/><path d="m17.66 17.66 1.41 1.41" /><path d="M2 12h2" /><path d="M20 12h2" /><path
							d="m6.34 17.66-1.41 1.41"
						/><path d="m19.07 4.93-1.41 1.41" /></svg
					>
				{/if}
			</button>
		</div>
	</div>
</nav>

<style lang="postcss">
	@reference 'tailwindcss';
	.navbar-mobile {
		height: calc(100vh - var(--spacing) * 16);
	}
</style>
