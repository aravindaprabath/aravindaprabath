<script>
	import { fly } from 'svelte/transition';

	let show = $state(false);
	let activeCategory = $state(null);

	$effect(() => {
		show = true;
	});

	import northbeamPayCover from '#lib/assets/northbeampay/northbeampay1.png';
	import canopymetricsCover from '#lib/assets/canopymetrics/canopymetrics1.png';
	import vanguardFinancialCover from '#lib/assets/vanguardfinancial/vanguardvinancial1.png';
	import StackStoreCover from '#lib/assets/stackstore/stackstore1.png';
	import StackStoreCover2 from '#lib/assets/stackstore/stackstore2.jpg';
	import eyeCandyCover from '#lib/assets/eyeCandy/eyecandy1.jpg';

	let projectList = $state([
		{
			projectName: '01. Northbeam Pay',
			projectCover: northbeamPayCover,
			categories: ['Product Design', 'Branding', 'Photography'],
			description:
				'Clearpath for Northbeam Pay Redesigning a small-business payments platform to replace fragmented screens with clear transaction feedback, reliable document uploads, and trustworthy revenue data.',
			projectUrl: '/projects/northbeampay'
		},

		{
			projectName: '02. Canopy Metrics',
			projectCover: canopymetricsCover,
			categories: ['Product Design', 'Branding', 'Photography'],
			description:
				'Canopy Metrics Designing an enterprise ESG reporting platform from the ground up to replace scattered supplier spreadsheets with automated emissions tracking and audit-ready compliance.',
			projectUrl: '/projects/canopymetrics'
		},
		{
			projectName: '03. Vanguard Financial',
			projectCover: vanguardFinancialCover,
			categories: ['Product Design', 'Branding'],
			description:
				'Vanguard Financial Systems (VFS) for Aether Treasury Redesigning an enterprise treasury platform to replace manual spreadsheets with real-time cash tracking and automated currency hedging.',
			projectUrl: '/projects/vanguardfinancial'
		},
		{
			projectName: '04. StackStore',
			projectCover: StackStoreCover,
			categories: ['Product Design', 'Branding', 'Graphic Design'],
			description:
				'StackStore UX Revamp As part of a recent UX initiative, I collaborated with a local e-commerce platform to audit the existing experience and solve critical usability bottlenecks. This case study highlights key friction points discovered during the audit and details the targeted design solutions implemented to optimize the overall user journey.',
			projectUrl: '/projects/stackstore'
		},
		{
			projectName: '05. Components',
			projectCover: eyeCandyCover,
			categories: ['Graphic Design', 'Photography'],
			description:
				'I love designing and experimenting with app components. After years of bringing ideas to life in Figma, I moved to code to explore polished interactions, responsive layouts, and real-world behavior—then test the results here.',
			projectUrl: '/projects/eyecandy'
		},
		{
			projectName: '06. Northbeam Pay',
			projectCover: northbeamPayCover,
			categories: ['Product Design', 'Branding'],
			description:
				'Clearpath for Northbeam Pay Redesigning a small-business payments platform to replace fragmented screens with clear transaction feedback, reliable document uploads, and trustworthy revenue data.',
			projectUrl: '/projects/northbeampay'
		},

		{
			projectName: '07. Canopy Metrics',
			projectCover: canopymetricsCover,
			categories: ['Product Design', 'Branding'],
			description:
				'Canopy Metrics Designing an enterprise ESG reporting platform from the ground up to replace scattered supplier spreadsheets with automated emissions tracking and audit-ready compliance.',
			projectUrl: '/projects/canopymetrics'
		},
		{
			projectName: '08. Vanguard Financial',
			projectCover: vanguardFinancialCover,
			categories: ['Product Design', 'Branding'],
			description:
				'Vanguard Financial Systems (VFS) for Aether Treasury Redesigning an enterprise treasury platform to replace manual spreadsheets with real-time cash tracking and automated currency hedging.',
			projectUrl: '/projects/vanguardfinancial'
		},
		{
			projectName: '09. StackStore',
			projectCover: StackStoreCover2,
			categories: ['Product Design', 'Branding', 'Graphic Design'],
			description:
				'StackStore UX Revamp As part of a recent UX initiative, I collaborated with a local e-commerce platform to audit the existing experience and solve critical usability bottlenecks. This case study highlights key friction points discovered during the audit and details the targeted design solutions implemented to optimize the overall user journey.',
			projectUrl: '/projects/stackstore'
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
				class=" mt-10 flex h-max w-full shrink-0 flex-col items-start justify-start py-0 md:w-250 md:py-20"
			>
				<!-- logo  -->
				<div class=" mb-3 flex h-auto w-full flex-col">
					<div>
						<div class=" text-4xl font-bold text-neutral-950">My Projects</div>
					</div>
					<div class=" mt-2 font-figtree text-2xl leading-9 text-neutral-600">
						A multidisciplinary archive spanning product design, brand identity, graphic design, and
						photography.
					</div>
					<!-- <div class=" italic">Product • Brand • Graphic Designer</div> -->
				</div>
				<!-- logo  -->

				<!-- Intro  -->
				<div class=" mb-10 flex w-full flex-col justify-start gap-5">
					<div class=" text-xl leading-8 text-neutral-500">
						<!-- Designing purposeful design systems, user interfaces, visual identities, and brand assets
					for modern products and growing teams. Currently available for remote freelance, full-time
					or contract collaborations.  -->

						Client commissions sit alongside independent experiments—each approached with the same
						level of craft and attention to detail. Filter by discipline below to explore.
					</div>
					<!-- <div class="flex flex-row flex-wrap gap-2">
					<a
						href="mailto:apranthilaka@gmail.com,apranthilaka@outlook.com"
						target="_blank"
						rel="noopener noreferrer"
						class="w-auto rounded-md border bg-neutral-950 px-4 py-2 text-lg text-white"
					>
						Get in contact
					</a>
					<a
						href="mailto:apranthilaka@gmail.com,apranthilaka@outlook.com"
						target="_blank"
						rel="noopener noreferrer"
						class="w-auto rounded-md border bg-neutral-950 px-4 py-2 text-lg text-white"
					>
						WhatsApp
					</a>
					<a
						href="mailto:apranthilaka@gmail.com,apranthilaka@outlook.com"
						target="_blank"
						rel="noopener noreferrer"
						class="w-auto rounded-md border bg-neutral-950 px-4 py-2 text-lg text-white"
					>
						Telegram
					</a>
				</div> -->
				</div>
				<!-- Intro  -->
				<!-- main links  -->
				<div class=" flex h-auto w-full flex-row flex-wrap justify-start gap-5">
					<button
						type="button"
						onclick={() => (activeCategory = null)}
						aria-pressed={activeCategory === null}
						class="flex cursor-pointer items-center justify-center border-b text-[17px] leading-8 transition-all delay-100 {activeCategory ===
						null
							? 'border-neutral-950 text-neutral-950'
							: 'border-neutral-300 text-neutral-500 hover:border-neutral-500 hover:text-neutral-950'}"
					>
						All Projects
					</button>

					<button
						type="button"
						onclick={() =>
							(activeCategory = activeCategory === 'Product Design' ? null : 'Product Design')}
						aria-pressed={activeCategory === 'Product Design'}
						class="flex cursor-pointer items-center justify-center border-b text-[17px] leading-8 transition-all delay-100 {activeCategory ===
						'Product Design'
							? 'border-neutral-950 text-neutral-950'
							: 'border-neutral-300 text-neutral-500 hover:border-neutral-500 hover:text-neutral-950'}"
					>
						Product Design
					</button>

					<button
						type="button"
						onclick={() => (activeCategory = activeCategory === 'Branding' ? null : 'Branding')}
						aria-pressed={activeCategory === 'Branding'}
						class="flex cursor-pointer items-center justify-center border-b text-[17px] leading-8 transition-all delay-100 {activeCategory ===
						'Branding'
							? 'border-neutral-950 text-neutral-950'
							: 'border-neutral-300 text-neutral-500 hover:border-neutral-500 hover:text-neutral-950'}"
					>
						Branding
					</button>

					<button
						type="button"
						onclick={() =>
							(activeCategory = activeCategory === 'Graphic Design' ? null : 'Graphic Design')}
						aria-pressed={activeCategory === 'Graphic Design'}
						class="flex cursor-pointer items-center justify-center border-b text-[17px] leading-8 transition-all delay-100 {activeCategory ===
						'Graphic Design'
							? 'border-neutral-950 text-neutral-950'
							: 'border-neutral-300 text-neutral-500 hover:border-neutral-500 hover:text-neutral-950'}"
					>
						Graphic Design
					</button>
					<button
						type="button"
						onclick={() =>
							(activeCategory = activeCategory === 'Photography' ? null : 'Photography')}
						aria-pressed={activeCategory === 'Photography'}
						class="flex cursor-pointer items-center justify-center border-b text-[17px] leading-8 transition-all delay-100 {activeCategory ===
						'Photography'
							? 'border-neutral-950 text-neutral-950'
							: 'border-neutral-300 text-neutral-500 hover:border-neutral-500 hover:text-neutral-950'}"
					>
						Photography
					</button>
				</div>
				<!-- main links   -->
			</div>
		{/if}
	</div>
	<div class="grid w-full grid-cols-[repeat(auto-fit,minmax(min(100%,500px),1fr))] gap-10">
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
