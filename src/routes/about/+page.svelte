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

<!-- Intro  -->
<div class="mb-10 flex h-auto w-full">
	{#if show}
		<div
			in:fly={{ y: 20, duration: 800 }}
			id="myDiv"
			class=" mt-10 flex h-max w-full shrink-0 flex-col items-start justify-start py-15 md:w-250 md:py-20"
		>
			<div class=" mb-3 flex h-auto w-full flex-col">
				<div>
					<div class=" text-4xl font-bold text-neutral-950">Hey, I'm Aravinda</div>
				</div>
				<div class=" mt-2 font-figtree text-2xl leading-9 text-neutral-600">
					Product & Graphic Design • Creative Thinking • Art
				</div>
			</div>
			<div class=" mb-10 flex w-full flex-col justify-start gap-5">
				<div class=" text-xl leading-8 text-neutral-500">
					This is my design studio and creative playground, a space to explore, experiment, and
					share ideas. I bridge product design, front-end engineering, and brand systems to build
					digital experiences that feel genuinely human. In a landscape crowded with AI and
					automated noise, I focus on what’s hardest to replace—analytical problem-solving, visual
					craft, and original creative direction. Open to full-time positions and collaborations.
				</div>
			</div>
		</div>
	{/if}
</div>
<!-- Intro  -->
