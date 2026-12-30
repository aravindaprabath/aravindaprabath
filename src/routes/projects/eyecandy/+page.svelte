<script>
	import Title from '#lib/components/Title.svelte';
	import { fly } from 'svelte/transition';
	import ComponentOne from './components/ComponentOne.svelte';
	import Heading from '#lib/components/Heading.svelte';
	let title = 'Beautiful Components';
	let content =
		'I love designing and experimenting with app components. After years of bringing ideas to life in Figma, I moved to code to explore polished interactions, responsive layouts, and real-world behavior—then test the results here.';

	let isVisible = $state(false);

	$effect(() => {
		isVisible = true;
	});
</script>

{#if isVisible}
	<div
		in:fly={{ y: 20, duration: 700 }}
		class="mb-10 flex h-auto w-full flex-col items-start justify-start gap-25 text-slate-800"
	>
		<div class="pt-30">
			<Heading
				heading="Beautiful Components"
				content="I love designing and experimenting with app components. After years of bringing ideas to life in Figma, I moved to code to explore polished interactions, responsive layouts, and real-world behavior—then test the results here."
			/>
		</div>

		<div class="grid w-full grid-cols-[repeat(auto-fit,minmax(600px,1fr))] gap-5">
			<div
				class=" border-line flex aspect-2/3 h-full w-full items-center justify-center rounded-xl border border-neutral-300"
			>
				Work In Progress
			</div>
			<div
				class=" border-line flex aspect-2/3 h-full w-full items-center justify-center rounded-xl border border-neutral-300"
			>
				Work In Progress
			</div>
			<div
				class=" border-line flex aspect-2/3 h-full w-full items-center justify-center rounded-xl border border-neutral-300"
			>
				Work In Progress
			</div>
			<div
				class=" border-line flex aspect-2/3 h-full w-full items-center justify-center rounded-xl border border-neutral-300"
			>
				Work In Progress
			</div>
			<div
				class=" border-line flex aspect-2/3 h-full w-full items-center justify-center rounded-xl border border-neutral-300"
			>
				Work In Progress
			</div>
			<div
				class=" border-line flex aspect-2/3 h-full w-full items-center justify-center rounded-xl border border-neutral-300"
			>
				Work In Progress
			</div>
			<div
				class=" border-line flex aspect-2/3 h-full w-full items-center justify-center rounded-xl border border-neutral-300"
			>
				Work In Progress
			</div>
			<div
				class=" border-line flex aspect-2/3 h-full w-full items-center justify-center rounded-xl border border-neutral-300"
			>
				Work In Progress
			</div>
			<div
				class=" border-line flex aspect-2/3 h-full w-full items-center justify-center rounded-xl border border-neutral-300"
			>
				Work In Progress
			</div>
			<div
				class=" border-line flex aspect-2/3 h-full w-full items-center justify-center rounded-xl border border-neutral-300"
			>
				Work In Progress
			</div>
			<div
				class=" border-line flex aspect-2/3 h-full w-full items-center justify-center rounded-xl border border-neutral-300"
			>
				Work In Progress
			</div>
			<div
				class=" border-line flex aspect-2/3 h-full w-full items-center justify-center rounded-xl border border-neutral-300"
			>
				Work In Progress
			</div>
			<div
				class=" border-line flex aspect-2/3 h-full w-full items-center justify-center rounded-xl border border-neutral-300"
			>
				Work In Progress
			</div>
			<div
				class=" border-line flex aspect-2/3 h-full w-full items-center justify-center rounded-xl border border-neutral-300"
			>
				Work In Progress
			</div>
			<div
				class=" border-line flex aspect-2/3 h-full w-full items-center justify-center rounded-xl border border-neutral-300"
			>
				Work In Progress
			</div>
		</div>
	</div>
{/if}
