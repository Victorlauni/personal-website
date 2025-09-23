<script lang="ts">
	import type { Snippet } from 'svelte';
	import TerminalSimCommand from '../terminal-sim-command.svelte';

	let {
		command,
		title,
		records,
		children
	}: {
		command: string;
		title: string;
		records?: InfoRecord[];
		children?: Snippet;
	} = $props();
</script>

<div class="mb-4">
	<TerminalSimCommand {command} />
	<div class="">
		{#if title}
			<h2 class="my-2 text-xl font-bold opacity-70 md:text-2xl"># {title}</h2>
		{/if}
		{#if records}
			{#each records as record (record.heading + record.year)}
				<div class="mt-2">
					<h3 class="text-lg font-semibold">{record.heading}</h3>
					<p class="italic">{record.subHeading}</p>
					<p class="text-sm text-gray-500">{record.year}</p>
					<ul class="mt-2 list-inside list-disc">
						{#each record.descriptions as desc (desc)}
							<li>{desc}</li>
						{/each}
					</ul>
				</div>
			{/each}
		{/if}
		{@render children?.()}
	</div>
</div>
