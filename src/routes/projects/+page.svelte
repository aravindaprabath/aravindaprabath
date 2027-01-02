<script>
	import { fly } from 'svelte/transition';
	import { onMount } from 'svelte';

	let show = $state(false);
	let activeCategory = $state(null);
	let filterInitialized = $state(false);

	onMount(() => {
		const savedCategory = sessionStorage.getItem('projects-active-category');
		activeCategory = savedCategory || null;
		filterInitialized = true;
	});

	$effect(() => {
		show = true;
	});

	$effect(() => {
		if (filterInitialized) {
			if (activeCategory) {
				sessionStorage.setItem('projects-active-category', activeCategory);
			} else {
				sessionStorage.removeItem('projects-active-category');
			}
		}
	});

	const creativeThinkingCover =
		'https://images.unsplash.com/vector-1751377728946-f6c04a2b836b?q=80&w=2670&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D';
	const northbeamPayCover =
		'https://images.unsplash.com/vector-1753382303820-ed001a70cb0b?q=80&w=2728&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D';
	const canopymetricsCover =
		'https://images.unsplash.com/vector-1787342975759-e382e07f6059?q=80&w=2674&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D';
	const vanguardFinancialCover =
		'https://images.unsplash.com/vector-1776173941949-9c53d6fc1598?q=80&w=2666&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D';
	const StackStoreCover =
		'https://images.unsplash.com/vector-1753356351217-c664c4cf56d3?q=80&w=2670&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D';
	const eyeCandyCover =
		'https://images.unsplash.com/vector-1747654045681-e8077a3e50bd?q=80&w=2670&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D';

	let projectList = $state([
		{
			projectName: 'Creative Thinking',
			projectCover: creativeThinkingCover,
			categories: ['Article', 'Creative Thinking'],
			description: 'Why Creative Thinking Is Still the Hardest Skill to Hire in the AI Era',
			projectUrl: '/projects/creativethinking'
		},
		{
			projectName: 'Clearpath for Northbeam Pay',
			projectCover: northbeamPayCover,
			description:
				'Redesigning a small-business payments platform to replace fragmented screens with clear transaction feedback, reliable document uploads, and trustworthy revenue data.',
			projectUrl: '/projects/northbeampay',
			categories: ['Product Design', 'Article']
		},

		{
			projectName: 'Canopy Metrics',
			projectCover: canopymetricsCover,
			description:
				'Canopy Metrics Designing an enterprise ESG reporting platform from the ground up to replace scattered supplier spreadsheets with automated emissions tracking and audit-ready compliance.',
			projectUrl: '/projects/canopymetrics',
			categories: ['Product Design']
		},
		{
			projectName: 'Vanguard Financial',
			projectCover: vanguardFinancialCover,
			description:
				'Vanguard Financial Systems (VFS) for Aether Treasury Redesigning an enterprise treasury platform to replace manual spreadsheets with real-time cash tracking and automated currency hedging.',
			projectUrl: '/projects/vanguardfinancial',
			categories: ['Product Design', 'Branding']
		},
		{
			projectName: 'Stack Store',
			projectCover: StackStoreCover,
			description:
				'A tactile publication and digital archive celebrating everyday landscapes through photography, interviews, maps, and experimental layouts.',
			projectUrl: '/projects/stackstore',
			categories: ['Product Design', 'Branding', 'Article']
		},
		{
			projectName: 'Eye Candy',
			projectCover: eyeCandyCover,
			description:
				'I love designing and experimenting with app components. After years of bringing ideas to life in Figma, I moved to code to explore polished interactions, responsive layouts, and real-world behavior—then test the results here.',
			projectUrl: '/projects/eyecandy',
			categories: ['Creative Thinking']
		}
	]);

	let filteredProjects = $derived(
		activeCategory
			? projectList.filter((project) => project.categories.includes(activeCategory))
			: projectList
	);
</script>

<div class="flex flex-col items-center">
	<div class="mb-10 flex h-auto w-full">
		{#if show}
			<div
				in:fly={{ y: 20, duration: 800 }}
				id="myDiv"
				class=" mt-10 flex h-max w-full shrink-0 flex-col items-start justify-start py-15 md:w-250 md:py-20"
			>
				<!-- logo  -->
				<div class=" mb-3 flex h-auto w-full flex-col">
					<div>
						<div class=" text-4xl font-bold text-neutral-950">My Projects</div>
					</div>
					<div class=" mt-2 font-figtree text-2xl leading-9 text-neutral-600">
						A curated body of work across the design, engineering, photography and art spaces I
						actively work in, pairing client commissions with independent builds. Each piece
						reflects structured problem-solving, human judgment, and craft. Filter below to explore.
					</div>
				</div>
				<!-- logo  -->

				<!-- main links  -->
				<div class=" mt-10 flex h-auto w-full flex-row flex-wrap justify-start gap-5">
					<button
						type="button"
						onclick={() => (activeCategory = null)}
						aria-pressed={activeCategory === null}
						class=" flex h-11 cursor-pointer items-center justify-center text-[17px] leading-8 transition-all delay-100 {activeCategory ===
						null
							? 'border-b border-neutral-800 text-neutral-950'
							: 'text-neutral-500 hover:text-neutral-950'}"
					>
						All Projects
					</button>

					<button
						type="button"
						onclick={() => (activeCategory = activeCategory === 'Article' ? null : 'Article')}
						aria-pressed={activeCategory === 'Article'}
						class=" flex h-11 cursor-pointer items-center justify-center text-[17px] leading-8 transition-all delay-100 {activeCategory ===
						'Article'
							? 'border-b border-neutral-800 text-neutral-950'
							: 'text-neutral-500 hover:text-neutral-950'}"
					>
						Articles
					</button>

					<button
						type="button"
						onclick={() =>
							(activeCategory = activeCategory === 'Product Design' ? null : 'Product Design')}
						aria-pressed={activeCategory === 'Product Design'}
						class=" flex h-11 cursor-pointer items-center justify-center text-[17px] leading-8 transition-all delay-100 {activeCategory ===
						'Product Design'
							? 'border-b border-neutral-800 text-neutral-950'
							: 'text-neutral-500 hover:text-neutral-950'}"
					>
						Product Design
					</button>

					<button
						type="button"
						onclick={() => (activeCategory = activeCategory === 'Branding' ? null : 'Branding')}
						aria-pressed={activeCategory === 'Branding'}
						class="flex h-11 cursor-pointer items-center justify-center text-[17px] leading-8 transition-all delay-100 {activeCategory ===
						'Branding'
							? 'border-b border-neutral-800 text-neutral-950'
							: 'text-neutral-500 hover:text-neutral-950'}"
					>
						Branding
					</button>

					<button
						type="button"
						onclick={() =>
							(activeCategory =
								activeCategory === 'Creative Thinking' ? null : 'Creative Thinking')}
						aria-pressed={activeCategory === 'Creative Thinking'}
						class="flex h-11 cursor-pointer items-center justify-center text-[17px] leading-8 transition-all delay-100 {activeCategory ===
						'Creative Thinking'
							? 'border-b border-neutral-800 text-neutral-950'
							: 'text-neutral-500 hover:text-neutral-950'}"
					>
						Creative Thinking
					</button>
				</div>
				<!-- main links   -->
			</div>
		{/if}
	</div>
	<div class="grid w-full grid-cols-[repeat(auto-fill,minmax(min(100%,400px),1fr))] gap-10">
		{#each filteredProjects as project, index (project.projectName)}
			<a
				href={project.projectUrl}
				in:fly|global={{ y: 50, duration: 500, delay: 100 + index * 150 }}
				class="flex flex-col overflow-hidden"
			>
				<div class="aspect-4/5 w-full overflow-hidden">
					<img
						class="h-full w-full object-cover object-center transition-transform duration-300 hover:scale-[1.008]"
						src={project.projectCover}
						alt={project.projectName}
					/>
				</div>
				<div class="flex-1 bg-white py-3">
					<p class="mt-2 text-xl font-semibold text-neutral-950">
						{project.projectName}
					</p>
					<p class="mt-1 line-clamp-2 text-[20px] leading-7 text-neutral-500">
						{project.description}
					</p>
				</div>
			</a>
		{/each}
	</div>
</div>
