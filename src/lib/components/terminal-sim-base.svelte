<script lang="ts">
	let { children } = $props();
</script>

<div class="my-4 flex w-full flex-col items-start gap-2 font-mono md:gap-4">
	{@render children()}
</div>
