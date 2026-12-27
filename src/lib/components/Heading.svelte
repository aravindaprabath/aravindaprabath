<script>
	let { heading, content } = $props();
</script>

<div class="w-full max-w-[1000px]">
	<p class="text-2xl font-semibold text-neutral-950">
		{heading}
	</p>

	<p class="mt-4 text-xl leading-8 text-neutral-500">
		{content}
	</p>
</div>
