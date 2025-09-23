<script>
	import PaginableList from '$lib/components/paginable-list.svelte';
	import TerminalSimBase from '$lib/components/terminal-sim-base.svelte';
	import TerminalSimCommand from '$lib/components/terminal-sim-command.svelte';
</script>

<TerminalSimBase>
	<TerminalSimCommand command="cd ~/projects" />
	<PaginableList />
</TerminalSimBase>
