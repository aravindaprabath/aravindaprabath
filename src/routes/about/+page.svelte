<script>
	import Title from '#lib/components/Title.svelte';
	import Heading from '#lib/components/Heading.svelte';
	import { fly } from 'svelte/transition';

	let northbeampay2 =
		'https://images.unsplash.com/photo-1553877522-43269d4ea984?q=80&w=2670&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D';

	let show = $state(false);

	$effect(() => {
		show = true;
	});
</script>

{#if show}
	<main
		in:fly={{ y: 20, duration: 700 }}
		class="mb-10 flex w-full flex-col items-start justify-start gap-25"
	>
		<div
			class=" mt-10 flex h-max w-full shrink-0 flex-col items-start justify-start py-15 md:w-250 md:py-20"
		>
			<Heading heading="About Me" content=" Open to full-time positions and collaborations." />
		</div>

		<div class="flex w-full flex-col" in:fly={{ y: 20, duration: 700, delay: 300 }}>
			<div class=" w-full overflow-hidden">
				<img
					class="h-full w-full object-cover object-center transition-transform duration-300 hover:scale-[1.008]"
					src={northbeampay2}
					alt="Neon Loom project preview"
				/>
			</div>
			<!-- <div class="mt-2 h-3 text-neutral-500 italic">
				Exploration 01 — Testing card surfaces, typographic contrast, and functional status accents
			</div> -->
		</div>
	</main>
{/if}
