<script lang="ts">
	import './layout.css';
	import favicon from '#lib/assets/favicon.svg';
	import type { LayoutProps } from './$types';

	let { children }: LayoutProps = $props();

	import { afterNavigate } from '$app/navigation';

	let container;

	afterNavigate(({ type }) => {
		// leave back/forward alone
		if (type !== 'popstate') {
			container?.scrollTo({ top: 0, behavior: 'instant' });
		}
	});
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<div
	class="bg-app m-auto no-scrollbar flex w-full max-w-[1920px] flex-col items-center justify-start p-5 pt-0 font-tlsans sm:p-10 sm:pt-0"
>
	<header
		class=" fixed z-50 flex h-25 w-full max-w-[1920px] shrink-0 flex-col items-start justify-center border bg-white px-5 text-sm sm:h-20 sm:flex-row sm:items-center sm:justify-between sm:px-10"
	>
		<div class="flex flex-row items-center gap-4">
			<a class=" font-tlsans text-2xl font-bold sm:text-2xl" href="/"> Aravinda </a>
		</div>

		<div class="flex flex-row flex-wrap items-center gap-5 text-base">
			<a
				class="flex items-center justify-center border-b border-white text-[17px] leading-8 text-neutral-500 transition-all delay-50 hover:border-neutral-500 hover:text-neutral-950"
				href="/projects"
			>
				Projects
			</a>

			<a
				class="flex items-center justify-center border-b border-white text-[17px] leading-8 text-neutral-500 transition-all delay-50 hover:border-neutral-500 hover:text-neutral-950"
				href="/about"
			>
				About
			</a>

			<a
				class="flex items-center justify-center border-b border-white text-[17px] leading-8 text-neutral-500 transition-all delay-50 hover:border-neutral-500 hover:text-neutral-950"
				href="/contact"
			>
				Contact
			</a>

			<a
				target="_blank"
				class="flex items-center justify-center border-b border-white text-[17px] leading-8 text-neutral-500 transition-all delay-50 hover:border-neutral-500 hover:text-neutral-950"
				href="https://dribbble.com/aravinda"
			>
				Visuals
			</a>
		</div>
	</header>

	<main
		bind:this={container}
		class=" mt-15 flex h-screen min-h-0 w-full flex-1 shrink-0 flex-col items-start justify-start sm:mt-20"
	>
		{@render children()}
	</main>
</div>

<style>
	/* Hide scrollbar for Chrome, Safari, and Opera */
	.no-scrollbar::-webkit-scrollbar {
		display: none;
	}

	/* Hide scrollbar for IE, Edge, and Firefox */
	.no-scrollbar {
		-ms-overflow-style: none; /* IE and Edge */
		scrollbar-width: none; /* Firefox */
	}
</style>
