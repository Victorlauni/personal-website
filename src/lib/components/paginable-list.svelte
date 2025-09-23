<script lang="ts">
	import TerminalSimCommand from './terminal-sim-command.svelte';
	import { page } from '$app/state';
	const records: RecordPreview[] = [
		{
			id: '1',
			title: 'My First Blog Post',
			description: 'This is a brief description of my first blog post.',
			date: '2023-10-01',
			tags: ['intro', 'personal']
			//thumbnailUrl: "https://via.placeholder.com/150"
		},
		{
			id: '2',
			title: 'Learning Svelte',
			description: 'Sharing my journey of learning Svelte and building web apps.',
			date: '2023-11-15',
			tags: ['svelte', 'webdev']
			//thumbnailUrl: "https://via.placeholder.com/150"
		}
		// Add more records as needed
	];
</script>

<TerminalSimCommand command="browse -i ." />
<div class="my-4 flex w-full flex-col">
	{#each records as record (record.id)}
		<a
			class="mb-4 rounded-lg border border-gray-400 p-4 text-left transition-all duration-100 hover:border-blue-400 dark:border-gray-700"
			href={page.url.pathname + '/' + record.id}
		>
			{#if record.thumbnailUrl}
				<img
					src={record.thumbnailUrl}
					alt="{record.title} thumbnail"
					class="mb-4 h-48 w-full rounded-md object-cover"
				/>
			{/if}
			<h3 class="mb-2 font-semibold">{record.title}</h3>
			<p class="mb-2 opacity-80">{record.description}</p>
			<p class="mb-2 text-[80%] italic opacity-60">
				Published on: {new Date(record.date).toLocaleDateString()}
			</p>
			<div class="flex flex-wrap gap-2">
				{#each record.tags as tag (tag)}
					<span
						class="rounded bg-blue-100 px-2.5 py-0.5 text-[70%] font-medium text-blue-800 dark:bg-blue-800 dark:text-blue-100"
						>{tag}</span
					>
				{/each}
			</div>
		</a>
	{/each}
</div>
