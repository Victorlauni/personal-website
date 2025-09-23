<script lang="ts">
	let { command = '' } = $props();
</script>

<div class="flex w-full">
	<span class="mr-2 text-green-500">➜</span>
	<span>{command}</span>
</div>
