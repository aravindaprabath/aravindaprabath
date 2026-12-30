<script>
	let { heading, content = undefined } = $props();
</script>

<div class="w-full max-w-[1000px]">
	<p class=" text-4xl font-bold text-neutral-950">
		{heading}
	</p>

	{#if content}
		<p class="mt-4 font-figtree text-2xl leading-9 text-neutral-600">
			{content}
		</p>
	{/if}
</div>
