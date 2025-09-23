<script>
	import constData from '$lib/const';
	import TerminalSimCommand from '../terminal-sim-command.svelte';
	const info = [
		{ label: 'Name', value: 'Victor Lau' },
		{ label: 'Location', value: 'Toronto, ON, Canada' },
		{ label: 'Role', value: 'Software Engineer' },
		{ label: 'Focus', value: 'Web development, Backend system' },
		{ label: 'Interests', value: 'Open Source, Game' },
		{ label: 'Languages', value: 'TypeScript, Python, Java, C#' },
		{ label: 'Hobbies', value: 'Music (Guitar), Photography, Workout, Self-learning' },
		{ label: 'Email', value: 'victor.lcc@outlook.com' }
	];

	// Simple ASCII logo (Apple)
	const logo = [
		'⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⣀⣀⣀⡀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀',
		'⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⣀⣴⣿⣿⣿⣿⣿⣿⣿⣶⣄⠀⠀⠀⠀⠀⠀⠀⠀⠀',
		'⠀⠀⠀⠀⠀⠀⠀⠀⢀⣶⣿⣿⡿⠛⠉⠉⠉⠛⢿⣿⣿⣷⣄⠀⠀⠀⠀⠀⠀⠀',
		'⠀⠀⠀⠀⠀⠀⢀⣴⣿⣿⣿⠋⡀⠀⠀⠀⠀⠀⠀⠙⣿⣿⣿⣿⣦⡀⠀⠀⠀⠀',
		'⠀⠀⣀⣰⣶⣿⣿⣿⣿⣿⣿⣀⣀⣀⣀⣀⣀⣰⣰⣶⣿⣿⣿⣿⣿⣿⣷⣦⣤⣀',
		'⠉⠉⠉⠉⠈⠉⠛⠛⠛⠛⣿⣿⡽⣏⠉⠉⠉⠉⠉⣽⣿⠛⠉⠉⠉⠉⠉⠉⠉⠁',
		'⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠉⠻⣷⣦⣄⣀⣠⣴⣾⡿⠃⠀⠀⠀⠀⠀⠀⠀⠀⠀',
		'⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠈⠛⠿⠿⠿⠟⠋⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀'
	];
</script>

<TerminalSimCommand command="fastfetch" />
<div class="flex w-full flex-col gap-4 rounded-lg font-mono sm:flex-row lg:gap-6">
	<div
		class="flex flex-col items-center justify-center text-xs select-none md:items-end md:text-sm lg:text-base xl:text-lg"
	>
		{#each logo as line (line)}
			<pre
				class="leading-3 font-bold text-black md:leading-3.5 lg:leading-4 xl:leading-4.5 dark:text-[#faffdc]">{line}</pre>
		{/each}
	</div>
	<div class="flex flex-col justify-center">
		<div class="mb-2">
			<span class="text-blue-800 dark:text-[#89b4fa]"
				>{constData.TERMINAL_USERNAME}@{constData.TERMINAL_HOSTNAME}</span
			>
			<br />
			<span
				>{'-'.repeat(
					constData.TERMINAL_HOSTNAME.length + constData.TERMINAL_USERNAME.length + 1
				)}</span
			>
		</div>
		<div>
			{#each info as item (item.label)}
				<div class="flex">
					<span class="w-24 shrink-0 text-red-800 md:w-30 lg:w-36 dark:text-[#f38ba8]"
						>{item.label}</span
					>
					<span class="text-cyan-900 dark:text-[#cdd6f4]">{item.value}</span>
				</div>
			{/each}
		</div>
	</div>
</div>
